# Research: sources/llvm-project/bolt/test/runtime/X86/Inputs/pie-exceptions-failed-split.s

## Purpose
This large X86 assembly fixture is a hand-modified PIE exception test case where a basic block was moved before a landing pad to reproduce a failed split scenario.

## Important APIs and Data Structures
Important symbols include `_Z3bari`, `_Z10throw_testiPPc`, `main`, GCC exception tables, LSDA labels, and `DW.ref.__gxx_personality_v0`. It contains detailed CFI and call-site table metadata.

## Control Flow
The code throws from `bar`, loops in `throw_test`, catches exceptions through landing pads, and returns through several argument-dependent exits. Parent tests use it to ensure BOLT can split or reject splitting safely around EH regions.

## Dependencies
It depends on x86_64 assembly, C++ exception runtime symbols, PIE relocation behavior, and parent test commands.

## Integration Points
It integrates BOLT's function splitting and exception table rewriting with a reduced regression input.

## Risks
The risk is misidentifying legal split points around landing pads and call-site ranges, which can corrupt exception unwinding.

## Test/Build Signals
Signals come from parent tests that assemble/link this fixture, run BOLT, and execute or check diagnostics for the transformed binary.
