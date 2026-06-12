# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_regs_cn9k_pf.h

## Purpose
This header defines CN9K/CN93/CN98 PF register offsets and bit masks used by the Octeon EP PF chip-specific implementation. It maps reset, PCI config, SDP ring, interrupt, mailbox, ring mapping, firmware status, and PEM window address helpers for CN9K-style devices.

## Important APIs/Data Structures
The file is macro-oriented. Major families are `CN93_SDP_R_IN_*()` for input/TX rings, `CN93_SDP_R_OUT_*()` for output/RX rings, `CN93_SDP_R_MBOX_*()` and `CN93_SDP_MBOX_*()` for PF/VF mailbox registers, `CN93_SDP_EPF_*_RINT*()` for non-IOQ interrupts, and `CN93_SDP_MAC_PF_RING_CTL_*()`/`CN98_SDP_MAC_PF_RING_CTL_*()` for ring topology extraction. It also defines the inline `cn9k_pemx_pfx_csx_pfcfgx()` helper for constructing PEM/PF config-space shadow addresses.

## Control Flow
There is no runtime flow beyond the inline PEM address helper. Chip setup code uses these macros to calculate register addresses from a ring, interrupt index, PF, PEM, or MAC number, then reads/writes the resulting CSRs through the PF MMIO and PCI window helpers.

## Dependencies
It includes `linux/bitfield.h` and uses `BIT_ULL`, `GENMASK_ULL`, `FIELD_PREP`, and `rounddown`. It is consumed by CN9K PF hardware setup code that fills `struct octep_hw_ops`.

## Integration Points
The generic PF queue code receives register pointers initialized from these macros. Mailbox setup uses the PF/VF mailbox data register addresses. Interrupt setup uses `CN93_NUM_NON_IOQ_INTR` and the interrupt mask bits. Firmware heartbeat/control mailbox signaling uses the OEI data bit definitions.

## Risks
Register math must match silicon layout exactly. The `CN93_SDP_IN_RING_TB_MAP()` macro references `CN93_SDP_N_RING_TB_MAP_START`, which is not defined in this header and may be dead code or a typo. Some VF interrupt indexed macros add `index + CN93_BIT_ARRAY_OFFSET` rather than multiplying, which deserves scrutiny against hardware documentation. Any width mismatch in RINFO or MAC ring control extraction can misconfigure SR-IOV ring ownership.

## Test/Build Signals
Build signal is successful compilation of the CN9K PF setup file using these macros. Runtime signals include successful CN93/CN98 probe, correct active ring count detection, queue register dumps, MSI-X/non-IOQ interrupt delivery, PF/VF mailbox operation, and stable firmware heartbeat handling.
