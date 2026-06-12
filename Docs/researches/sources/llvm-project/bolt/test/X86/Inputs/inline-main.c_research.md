# Research: sources/llvm-project/bolt/test/X86/Inputs/inline-main.c

## Purpose
This C fixture supplies the caller side for a small cross-file inlining or call-graph test.

## Important APIs/Data Structures
The file declares `extern void foo();` and defines `int main()`. There are no local data structures beyond the external function declaration.

## Control Flow
`main` calls `foo` once and then returns zero. The path is intentionally straight-line.

## Dependencies
The source depends on a separate definition of `foo`, supplied by `inline-foo.c` in this input group. It also depends on the C runtime entry sequence used by the test build.

## Integration Points
BOLT can use the resulting call edge from `main` to `foo` for inlining, layout, or patch-entry tests. The source filename also appears in ELF symbol/debug metadata in related YAML fixtures.

## Risks
If linked without `inline-foo.c`, the symbol remains unresolved. If the compiler aggressively inlines or internalizes `foo`, the test may lose the intended explicit call edge.

## Test/Build Signals
Build success requires resolving `foo`. Runtime success is simply process exit code zero after the side effect performed by `foo`.
