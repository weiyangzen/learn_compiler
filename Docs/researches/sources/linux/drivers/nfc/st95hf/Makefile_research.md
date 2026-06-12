# Research: sources/linux/drivers/nfc/st95hf/Makefile

## Purpose

This Makefile wires the ST95HF NFC transceiver driver into kbuild.

## Important APIs/Data Structures

- `obj-$(CONFIG_NFC_ST95HF)` adds the composite `st95hf.o` object when the Kconfig symbol is enabled.
- `st95hf-objs := spi.o core.o` links SPI transport support and core NFC digital logic into the module.

## Control Flow

There is no runtime control flow. Kbuild evaluates `CONFIG_NFC_ST95HF` and compiles the composite object from the listed source objects.

## Dependencies

The file depends on Kbuild composite-object syntax and on `CONFIG_NFC_ST95HF` from the local Kconfig. Runtime dependencies are implied by the sources: SPI and NFC digital support.

## Integration Points

The Makefile integrates the ST95HF implementation with the parent NFC drivers build. `spi.o` provides bus access while `core.o` provides the NFC digital-facing driver logic.

## Risks

Object list drift would break the module if either SPI transport or core logic were renamed or split. Because this is a single composite module, source-level dependencies between `spi.o` and `core.o` must remain within the same module or use explicit exports.

## Test/Build Signals

Build tests should verify that enabling `CONFIG_NFC_ST95HF` compiles both `spi.c` and `core.c` into `st95hf.o` and produces no unresolved symbols against SPI or NFC digital APIs.
