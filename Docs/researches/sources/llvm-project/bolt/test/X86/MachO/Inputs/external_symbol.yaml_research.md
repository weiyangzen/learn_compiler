# Research: sources/llvm-project/bolt/test/X86/MachO/Inputs/external_symbol.yaml

## Purpose
This YAML encodes a minimal x86-64 Mach-O executable used to test BOLT's Mach-O handling of external symbols, stubs, lazy binding, GOT-style pointers, and export metadata.

## Important APIs/Data Structures
The main structures are Mach-O `FileHeader`, `LC_SEGMENT_64` load commands for `__TEXT`, `__DATA`, and `__LINKEDIT`, dyld bind/rebase opcode streams, symbol table `NameList`, `StringTable`, `IndirectSymbols`, and `FunctionStarts`.

## Control Flow
The `__text` section contains one exported `_main` function and a call through a stub. `__stubs`, `__stub_helper`, and lazy pointer sections model the control transfer to the undefined `_f` symbol.

## Dependencies
The file depends on YAML-to-Mach-O tooling, Mach-O loader command semantics, dyld binding opcodes, and x86-64 Mach-O relocation/bind conventions.

## Integration Points
It integrates with Mach-O BOLT tests through `yaml2obj`-style materialization and lets tests inspect symbol resolution without building on macOS.

## Risks
Small changes to offsets, indirect symbol indexes, or bind opcode order can invalidate the object. External `_f` must remain represented as undefined/lazy-bound for the intended coverage.

## Test/Build Signals
The key signals are successful YAML parsing into a Mach-O object and BOLT/objdump output showing `_main`, `_f`, `dyld_stub_binder`, stubs, and indirect symbols consistently.

