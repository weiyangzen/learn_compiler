# Research: sources/llvm-project/bolt/test/X86/Inputs/jmpjmp.s

## Purpose
This assembly fixture tests BOLT jump-chain simplification over a function containing consecutive unconditional jumps and profile annotations.

## Important APIs/Data Structures
The file defines `main` and `testfunc`. It uses labels `.LBB07_br`, `.LFT1_br`, `.Ltmp6_br`, `.Ltmp7`, and `.Ltmp8`, along with `FDATA` records that annotate branch edges.

## Control Flow
`main` calls `testfunc` and returns. `testfunc` jumps from `.LBB07_br` to `.Ltmp6`, then from `.Ltmp6_br` to `.Ltmp8`, which returns. A second path through `.LFT1` jumps to `.Ltmp7`, but `.Ltmp7` is effectively an intermediate label before the common return block.

## Dependencies
The fixture depends on x86-64 assembly, CFI directives, and BOLT's interpretation of `FDATA` profile comments.

## Integration Points
BOLT integrates this input through CFG construction and unconditional-jump forwarding. The branch profile records tie labels to expected edges, so optimization must keep profile meaning aligned with rewritten control flow.

## Risks
Over-aggressive jump threading can remove labels still referenced by profile data or debug metadata. Under-aggressive handling leaves redundant jumps and fails the intended optimization signal.

## Test/Build Signals
Expected signals are successful assembly, recognition of the jump chain in `testfunc`, and output where redundant jump-to-jump patterns are simplified while `main` still calls a returning function.
