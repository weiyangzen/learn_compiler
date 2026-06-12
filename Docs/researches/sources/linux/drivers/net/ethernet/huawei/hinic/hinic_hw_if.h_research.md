# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_if.h

## Purpose

This header defines the HiNIC PCI hardware-interface abstraction, function attribute bitfields, DMA/MSI-X bitfields, BAR indices, function/module enums, state enums, and inline register accessors.

## Important APIs/Data Structures

- `struct hinic_hwif` stores the PCI device, mapped configuration BAR, mapped interrupt BAR, and decoded `struct hinic_func_attr`.
- `struct hinic_func_attr` caches function id, PF id, PCI interface id, function type, PPF id, IRQ/AEQ/CEQ/DMA counts, and VF offset.
- Macros such as `HINIC_HWIF_NUM_AEQS`, `HINIC_HWIF_FUNC_IDX`, `HINIC_IS_VF`, and `HINIC_IS_PPF` are widely used accessors.
- `enum hinic_mod_type` defines management modules such as COMM, L2NIC, CFGM, and HILINK.
- Inline `hinic_hwif_read_reg` and `hinic_hwif_write_reg` wrap MMIO access with big-endian conversion.

## Control Flow

- `hinic_init_hwif` fills `struct hinic_hwif` and decodes attribute fields using macros in this header.
- Other layers test function type and counts through accessor macros instead of reading CSRs directly.
- Register users pass CSR offsets to the inline read/write helpers to preserve consistent endianness.
- MSI-X state and attribute functions declared here are implemented in `hinic_hw_if.c`.

## Dependencies

- Includes PCI, IO, type, and byteorder declarations.
- Referenced by every other listed hardware source/header.
- Its module ids are used by management, mailbox, command queue, device, and IO commands.

## Integration Points

- BAR constants select the configuration, interrupt, and doorbell BARs used by HWIF and IO code.
- Function-type helpers decide whether management commands go directly to management CPU or through mailbox.
- Doorbell and outbound state enums are used by device/IO bring-up recovery paths.
- MSI-X defaults are used by EQ initialization when setting interrupt attributes.

## Risks

- Bitfield masks and shifts must match hardware registers; they are central to function identity and resource sizing.
- The read/write helpers assume configuration registers are stored big-endian relative to CPU memory.
- Function type values are used in branching across the driver; incorrect decoding changes PF/VF behavior.
- `HINIC_FUNC_TYPE` and related macros do no null checking.

## Test/Build Signals

- Build signal: all hardware layers compile against these shared enums, macros, and inline accessors.
- Runtime signal: decoded `hwif->attr` values produce valid IRQ, AEQ, CEQ, PF/VF, and function-index behavior.
- Error signal: invalid MSI-X indices should be rejected by implementation functions using `num_irqs` from this header.
