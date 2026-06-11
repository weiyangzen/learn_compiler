# Research: sources/libabigail/include/abg-traverse.h

Source group: `group-004733-3ab3865ca954`
Grouped report: `Docs/researches/groups/group-004733-3ab3865ca954_research.md`

## `sources/libabigail/include/abg-traverse.h`
Purpose: defines the minimal base abstractions for visitor-driven traversal of node hierarchies, especially IR trees.

Important symbols/configuration:
- `ir::node_visitor_base` is an empty root for visitor hierarchies.
- `ir::traversable_base` is the root for visitable node types, with internal `visiting()` state and documented expectations for derived `traverse(...)` overloads.

Dependencies:
- Includes only `abg-fwd.h`; the header is intentionally lightweight and generic.

Integration role:
- Establishes the traversal contract used by IR nodes without forcing a single concrete visitor signature into the base class.
- The commented-out virtual `traverse(node_visitor_base&)` shows the design choice: derived classes define typed visitor overloads that hide this conceptual base API.

Risks:
- The API is largely documentary in this header; correct use depends on conventions enforced elsewhere.
- Hidden overloads can make traversal APIs harder to discover and easier to misuse.
- The `visiting` state suggests re-entrancy/recursion protection, but policy is not visible here.

Study notes:
- This is a framework seam, not a complete traversal API. Read with the concrete IR visitor types and node implementations.
- The key design idea is compile-time specialization of visitor interfaces while retaining a shared “traversable” concept.
