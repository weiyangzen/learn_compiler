# Research: sources/llvm-project/bolt/test/X86/icp-inline.s

## Purpose
Verifies that `--icp-inline` controls whether indirect-call promotion candidates are inlined when small-function inlining is also enabled.

## Important APIs/Data Structures
The fixture defines tiny `bar`, `foo`, `main`, and a `funcs` table; fdata marks the indirect call target profile.

Source-level symbols observed: `bar`, `foo`, `main`, `funcs`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
Without `--icp-inline`, BOLT's printed ICP output contains `callq bar`; with `--icp-inline`, the promoted call to `bar` is absent and the original indirect call remains in the printed section.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- No explicit REQUIRES/XFAIL/UNSUPPORTED directive appears in the listed file.
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates indirect-call promotion, top-N call target selection, small-function inlining thresholds, and profile data.

## Risks
A regression could inline promoted call targets even when disabled, or fail to honor `--icp-inline` when both ICP and inlining are active.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: link_fdata %s %t.o %t.fdata`
- `RUN: llvm-strip --strip-unneeded %t.o`
- `RUN: %clang %cflags %t.o -o %t.exe -Wl,-q -nostdlib -pie`
- `RUN: llvm-bolt %t.exe --icp=calls --icp-calls-topn=1 --inline-small-functions\`
- `RUN:   -o %t.null --lite=0 \`
- `RUN:   --inline-small-functions-bytes=4 --print-icp --data %t.fdata \`
- `RUN:   | FileCheck %s --check-prefix=CHECK-NO-ICP-INLINE`

Representative check anchors:
- `CHECK-NO-ICP-INLINE: Binary Function "main" after indirect-call-promotion`
- `CHECK-NO-ICP-INLINE: callq bar`
- `CHECK-NO-ICP-INLINE: End of Function "main"`
- `CHECK-ICP-INLINE: Binary Function "main" after indirect-call-promotion`
- `CHECK-ICP-INLINE: callq *(%rcx,%rax,8)`
- `CHECK-ICP-INLINE-NOT: callq bar`
- `CHECK-ICP-INLINE: End of Function "main"`

