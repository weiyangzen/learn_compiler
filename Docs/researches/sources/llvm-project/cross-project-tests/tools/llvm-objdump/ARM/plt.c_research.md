# Research: sources/llvm-project/cross-project-tests/tools/llvm-objdump/ARM/plt.c

## Purpose

`plt.c` verifies `llvm-objdump` disassembly of ARM and Thumb PLT entries across little-endian, big-endian, BE8, short, long, and mixed PLT encodings.

## Important APIs/Data Structures

- The C source declares external `func1`, `func2`, and `func3`, and `_start()` calls them to force PLT entries.
- RUN lines use clang and ld.lld for ARM/Thumb shared objects.
- Custom linker scripts place `.text`, `.plt`, and `.got.plt` to force long and mixed PLT forms.
- FileCheck prefixes `CHECK`, `THUMB`, `CHECKLONG`, `CHECKMIX`, `LE`, `BE`, `BE8`, and `NOBE8` validate disassembly and ELF flags.

## Control Flow

The test builds multiple shared objects for ARM and Thumb target triples, runs `llvm-objdump -d` with stable formatting flags, and uses `obj2yaml` to check BE8 flag presence or absence. The same source drives all variants by relying on unresolved external calls.

## Dependencies

It requires `ld.lld`, clang, ARM target support, llvm-objdump, obj2yaml, and FileCheck. It also uses linker-script support to control section addresses.

## Integration Points

The file links lld's ARM PLT generation with llvm-objdump's ARM/Thumb decoder and ELF flag reporting through obj2yaml. It is gated by the local ARM lit config.

## Risks

Expected immediate values and instruction sequences are tightly coupled to lld PLT layout and objdump formatting. Target default changes, BE8 flag handling, or disassembler mnemonic formatting can break checks.

## Test/Build Signals

A passing run shows expected `.text` calls to `<func*@plt>`, correct PLT instruction sequences for each encoding mode, and correct `EF_ARM_BE8` YAML presence for BE8 cases only.
