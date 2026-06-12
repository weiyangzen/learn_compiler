# Research: sources/linux/drivers/thunderbolt/nhi_regs.h

## Purpose

`nhi_regs.h` defines the MMIO and PCI config register ABI used by the NHI driver and Ice Lake-specific NHI operations. It describes DMA ring descriptors, ring option flags, interrupt status/mask registers, mailbox registers, reset/capability registers, and Ice Lake vendor-specific capability offsets.

## Important APIs and Data Structures

- `enum ring_flags` defines option bits for NHI rings: isoch enable, end-to-end flow control, PCI no-snoop, raw mode, and enable.
- `struct ring_desc` is the packed hardware descriptor format with DMA address, length, EOF/SOF fields, descriptor flags, and timestamp field.
- Ring register base macros cover TX/RX descriptor tables, TX/RX options, ring notifications, interrupt masks, interrupt clear, interrupt throttling, and MSI-X vector allocation.
- Capability/reset/mailbox macros include `REG_CAPS`, `REG_RESET`, `REG_INMAIL_DATA`, `REG_INMAIL_CMD`, `REG_OUTMAIL_CMD`, and `REG_FW_STS`.
- Ice Lake VSEC macros cover firmware readiness, UUID, LTR, LC mailbox, and force-power configuration.
- `enum icl_lc_mailbox_cmd` defines controller-specific LC mailbox command values.

## Control Flow

This header has no executable flow. It defines the offsets and bitfields used by `nhi.c` to program DMA rings, interrupts, reset, throttling, and firmware mailboxes. `nhi_ops.c` uses the VSEC definitions to force power, wait for firmware readiness, send LC mailbox commands, and program LTR.

## Dependencies

- Includes `<linux/types.h>`.
- Uses kernel bit macros such as `BIT()` and `GENMASK()` through the broader kernel include environment.
- References `enum ring_desc_flags`, which is defined in the Thunderbolt core headers used with this file.

## Integration Points

- Ring descriptor layout must match hardware and the coherent descriptor arrays allocated by `tb_ring_alloc()`.
- Register offsets are consumed by `nhi.c` MMIO helpers such as `ring_desc_base()`, `ring_options_base()`, interrupt scanning, mailbox commands, and reset logic.
- VSEC offsets are consumed by `nhi_ops.c` through PCI config reads/writes.

## Risks

- Bitfield layout in `struct ring_desc` is hardware-facing and packed; compiler/layout assumptions must match the platform ABI.
- Interrupt register counts depend on `nhi->hop_count`; mistakes in count formulas can leave status bits uncleared or masks unprogrammed.
- Auto-clear and mask-clear behavior differs across hardware, so register definitions must be used with the matching quirk logic.
- VSEC offsets are platform-specific; applying Ice Lake operations to unsupported hardware can write the wrong config registers.

## Test and Build Signals

- Compile-time users validate macro names and descriptor field access.
- Runtime validation comes from successful ring start/stop, interrupts, mailbox command completion, and host reset behavior.
- MSI-X vector allocation can be checked through per-ring interrupts and correct vector programming in `REG_INT_VEC_ALLOC_BASE`.
