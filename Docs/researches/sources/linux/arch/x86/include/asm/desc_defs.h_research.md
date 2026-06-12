# Research: sources/linux/arch/x86/include/asm/desc_defs.h

## Purpose
Defines the raw x86 descriptor structures, bitfield layouts, and descriptor-attribute constants used by `desc.h` and related low-level code.

## Important APIs/Data Structures
Important types or enums: `desc_struct`, `ldttss_desc`, `idt_bits`, `idt_data`, `gate_struct`, `desc_ptr`. Notable macros/constants: `_ASM_X86_DESC_DEFS_H`, `_DESC_ACCESSED`, `_DESC_DATA_WRITABLE`, `_DESC_CODE_READABLE`, `_DESC_DATA_EXPAND_DOWN`, `_DESC_CODE_CONFORMING`, `_DESC_CODE_EXECUTABLE`, `_DESC_S`, `_DESC_DPL`, `_DESC_PRESENT`, `_DESC_LONG_CODE`, `_DESC_DB`.

## Control Flow
There is no runtime flow; the file provides layout contracts for later descriptor construction and interpretation.

## Dependencies
Direct dependencies are `linux/types.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to descriptor-table construction and activation.

## Risks
Bitfield layout and packed structure shape must match the architecture exactly, especially across 32-bit and 64-bit builds.

## Test/Build Signals
Relevant signals are compile-time coupling to 1 include(s), 47 macro/constant definition(s), header size of about 198 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
