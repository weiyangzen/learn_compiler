# Research: sources/linux/arch/mips/include/asm/mips-boards/generic.h

## Purpose
This header collects generic board-level constants used across older MIPS evaluation systems. It exposes display register addresses, revision register interpretation, and a small PCI initialization hook.

## Important APIs/data structures
- Display registers: `ASCII_DISPLAY_WORD_BASE`, `ASCII_DISPLAY_POS_BASE`.
- Revision decoding constants: `MIPS_REVISION_REG`, `MIPS_REVISION_CORID_*`, `MIPS_REVISION_SCON_*`.
- `MIPS_REVISION_CORID` and `MIPS_REVISION_SCONID`: macros that directly `ioremap()` and read the revision register.
- External `mips_revision_sconid`.
- `mips_pcibios_init()`: declared when `CONFIG_PCI` is enabled, otherwise stubbed to a no-op.

## Control flow
1. Callers evaluate `MIPS_REVISION_CORID` or `MIPS_REVISION_SCONID`.
2. Each macro performs an `ioremap(MIPS_REVISION_REG, 4)` and dereferences the mapped word.
3. Higher-level board-selection or initialization code branches on the resulting core/controller IDs.

## Dependencies
- Includes `addrspace.h`, `byteorder.h`, and `bonito64.h`.
- Depends on `ioremap()` being available during the caller's execution context.

## Integration points
- Used by legacy MIPS board-detection code and ASCII display helpers.
- `mips_pcibios_init()` connects board code to PCI host bridge initialization.

## Risks
- The revision macros call `ioremap()` on every evaluation and never unmap, which is acceptable only in limited boot-time contexts and is a poor fit for repeated runtime use.
- Raw dereference of the mapped value assumes the register is safely accessible and correctly endian-configured.
- Artificial `CORID`/`SCON` values widen the semantic space, so consumers must distinguish hardware IDs from synthetic values.

## Test/build signals
- Build signal is successful inclusion in legacy board support code.
- Runtime signals are correct board/controller identification and successful optional PCI init dispatch.
