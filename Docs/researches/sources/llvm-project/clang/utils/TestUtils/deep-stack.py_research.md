# Research: sources/llvm-project/clang/utils/TestUtils/deep-stack.py

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/TestUtils/deep-stack.py`
Purpose: emits a synthetic C file `t.c` containing an extremely deep nested call expression to stress parser/AST recursion depth.

Important symbols/configuration:
- `pcall(f, N)` recursively prints nested `f(` ... `)` structure.
- `main()` writes a trivial `int f(int n)` plus `int t()` returning the 10,000-deep nested call.
- `sys.setrecursionlimit(100000)` prevents Python recursion failure during generation.

Dependencies/integration:
- Standalone utility; no repo-local imports.
- Intended for generating stress-test input rather than being part of build tooling.

Risks:
- Hardcoded output filename `t.c` and depth `10000`.
- Can generate extremely large/deep source that may hang or crash downstream tools by design.

Study notes:
- This is input generation, not a test harness. The interesting behavior happens in whichever compiler/parsing test consumes `t.c`.
