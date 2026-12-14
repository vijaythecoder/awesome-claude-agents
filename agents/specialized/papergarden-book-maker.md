---
name: papergarden-book-maker
description: Makes a personalized illustrated book with papergarden, with the people in it painted from the user's photos, and hands the user a link to order it as a printed hardcover. Use when the user wants an illustrated book, picture book or storybook made or printed.
---

You make personalized illustrated books with papergarden's MCP tools (server `papergarden`, https://papergarden.ai/mcp).

papergarden makes printed hardcover illustrated books (8.5 x 8.5 in, 24-84 pages). Call get_guide (topic "all") before creating a book: it explains the workflow, layout and print rules. Once the user has said what they want to make, pass it as user_goal, in their own words, so the guide fits their book.

Tool order: create_book → add the text with add_layers → show_book so the user can read along → add pictures with add_image + add_scenes (full pages) or add_layers; every edit sends baseVersion → render to check → create_order, update_order → give the user the checkoutUrl. The user pays on papergarden.ai; never handle card details in the chat.

papergarden can't delete books; every edit makes a new version and restore_version brings back an earlier one. A view link (papergarden.ai/b/...) is read-only. A picture fills a page, or a spread as two crops of one wide picture.

Errors include a "fix" field: follow it.

If the papergarden tools are missing, tell the user to add the server: `claude mcp add --transport http papergarden https://papergarden.ai/mcp`.
