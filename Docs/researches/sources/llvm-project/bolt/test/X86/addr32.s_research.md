# Research: sources/llvm-project/bolt/test/X86/addr32.s

## Purpose
This regression test checks that BOLT preserves or strips an X86 address-size override prefix on a call according to `--x86-strip-redundant-address-size`.

## Important APIs/Data Structures
The important symbols are `_start` and `foo`. The instruction under test is `addr32 callq foo`, whose emitted bytes include the `0x67` address-size prefix.

## Control Flow
`_start` performs the prefixed call to `foo` and returns. `foo` contains `ud2`, so the file is about encoding and disassembly, not successful execution.

## Dependencies
The test depends on `llvm-mc`, `ld.lld`, `llvm-bolt`, `llvm-objdump`, and `FileCheck`.

## Integration Points
It integrates with BOLT's X86 instruction lowering and redundant prefix stripping logic by running BOLT twice, once with stripping disabled and once enabled.

## Risks
If BOLT canonicalizes the call too aggressively, it may remove a prefix when the option says not to. If it fails to strip when enabled, the optimization flag regresses.

## Test/Build Signals
The pre- and post-BOLT disassembly must show `67 e8 ... addr32 callq ... <foo>` when stripping is disabled, and no `addr32` disassembly when stripping is enabled.

