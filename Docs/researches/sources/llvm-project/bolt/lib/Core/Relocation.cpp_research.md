# Research: sources/llvm-project/bolt/lib/Core/Relocation.cpp

## Purpose

This file implements architecture-aware ELF relocation utilities for BOLT. It classifies supported relocation types, determines encoded sizes, skips ignorable relocations, encodes/extracts relocation values, identifies GOT/TLS/PC-relative/special relocations, emits relocation expressions, and prints relocation records.

## Important APIs and Data Structures

- `Relocation::Arch` selects behavior for x86-64, AArch64, RISCV32, and RISCV64.
- `isSupported`, `getSizeForType`, `skipRelocationType`, `encodeValue`, `canEncodeValue`, and `extractValue` dispatch to architecture-specific helpers.
- Classification APIs include `isGOT`, `isX86GOTPCRELX`, `isX86GOTPC64`, `isNone`, `isRelative`, `isIRelative`, `isTLS`, `isInstructionReference`, and `isPCRelative`.
- Type factories include `getNone`, `getPC32`, `getPC64`, `getAbs64`, `getRelative`, and `getType`.
- Instance APIs `emit`, `createExpr`, `createExpr(..., RetainedValue)`, `getComposeOpcodeFor`, and `print` handle output emission and diagnostics.
- RISC-V reserved TLS relocation enum values are defined locally for relocation numbers not exposed by the included ELF headers.

## Control Flow

Most public static functions switch on `Relocation::Arch` and delegate to per-architecture switch tables. Support and size tables enumerate known relocation constants. Encoding handles only a subset needed for value emission: x86 absolute/PC32, AArch64 absolute/prel/call26/jump26, and RISC-V absolute 32/64. Extraction decodes x86 sign-extended PC-relative values, AArch64 branch/ADR/ADRP/load/store/add/mov immediates, and RISC-V U/I/S/J/B/compressed immediate layouts.

Instance emission asks for the size, builds an `MCExpr` from symbol/addend or constant, subtracts a temporary label for PC-relative relocations, and emits the value through `MCStreamer`. RISC-V retained-value composition uses `MCBinaryExpr::Add` or `Sub` for `R_RISCV_ADD32`/`SUB32`.

## Dependencies

The file depends on `Relocation.h`, LLVM ELF relocation constants, `Triple`, object relocation references, MC context/expression/streamer/symbol APIs, and LLVM sign/bit-width helpers.

## Integration Points

Object readers use these helpers to decide whether relocations can be processed or skipped. Binary rewriting and emission use `createExpr`/`emit` to reproduce relocation values in generated sections. Architecture-specific disassembly and instruction-reference logic depends on `isInstructionReference`, especially for RISC-V PC-relative low relocations. Jump-table, GOT, TLS, and dynamic relocation handling use classification APIs.

## Risks

Unsupported architecture/type paths frequently call `llvm_unreachable`, so callers must filter with `isSupported` and set `Relocation::Arch` correctly. Several factories are not implemented for RISC-V, including `getPC64`, `getRelative`, and `isIRelative`. `canEncodeValueAArch64` only handles call/jump26 and other AArch64 types hit unreachable. RISC-V GOT extraction reads paired AUIPC/load contents for some relocations and assumes callers provide the combined contents. The local reserved relocation numbers should be revisited when LLVM ELF headers change.

## Test and Build Signals

Tests should cover every listed supported relocation type per architecture for size/classification, extraction of representative AArch64 and RISC-V instruction encodings, x86 sign extension, PC-relative expression creation, RISC-V retained add/sub composition, and rejection or skipping of `NONE`, AArch64 TLSDESC call/LD_PREL skip cases, and RISC-V RELAX. Cross-architecture tests must explicitly set `Relocation::Arch`.
