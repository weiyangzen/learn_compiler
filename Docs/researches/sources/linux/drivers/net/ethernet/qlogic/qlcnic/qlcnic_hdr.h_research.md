# Research: sources/linux/drivers/net/ethernet/qlogic/qlcnic/qlcnic_hdr.h

## Purpose

This header defines low-level qlcnic hardware constants, CRB address mapping macros, device-state values, interrupt register metadata, mailbox register offsets, firmware status fields, port modes, flash registers, helper bit macros, and NIU pause/link-control helpers used by the qlcnic driver.

## Important APIs/Data Structures

- Hardware hub/agent enums and `QLCNIC_HW_CRB_HUB_AGT_ADR_*` macros describe CRB address composition for hardware blocks.
- `QLCNIC_PCI_CRB_WINDOW()`, `QLCNIC_CRB_*`, `QLCNIC_CAM_RAM()`, `QLCNIC_REG()`, and `QLCNIC_REG_2()` build register addresses for CRB, CAM RAM, mailbox, link, WOL, and firmware state registers.
- `QLCNIC_CDRP_CRB_OFFSET`, `QLCNIC_CDRP_ARG(i)`, and `QLCNIC_SIGN_CRB_OFFSET` define the 82xx CDRP mailbox register interface consumed by mailbox command code.
- Device-state and opmode constants include `QLCNIC_DEV_*`, `QLCNIC_DEV_NPAR_*`, `QLCNIC_TYPE_*`, `QLCNIC_MGMT_FUNC`, `QLCNIC_PRIV_FUNC`, `QLCNIC_NON_PRIV_FUNC`, SR-IOV function modes, and VLAN operation modes.
- `struct qlcnic_legacy_intr_set` plus `QLCNIC_LEGACY_INTR_CONFIG` describe legacy interrupt vector/status/mask register mapping per function.
- Utility macros `BIT_0` through `BIT_31`, `LSB`, `MSB`, `LSW`, `MSW`, `LSD`, and `MSD` support register bitfields and 64-bit address splitting.
- NIU helpers manipulate GBE/XG pause-control bits, PHY speed/duplex/link bits, and promisc/allmulti mode constants.
- `struct crb_128M_2M_sub_block_map` and `struct crb_128M_2M_block_map` model 128M-to-2M CRB address window mapping.

## Control Flow

- This header has no executable control flow, but it shapes control flow in implementation files through shared constants and macros.
- Mailbox code writes command signatures and arguments to CDRP registers defined here, then polls the CDRP response register.
- IDC and reset code compare firmware/device state registers against `QLCNIC_DEV_*` and NPAR state values from this header.
- Ettool link, pause, WOL, and register-dump paths use the port-mode, link-speed, NIU pause, and WOL register macros defined here.
- Interrupt setup code can instantiate `QLCNIC_LEGACY_INTR_CONFIG` to map each PCI function's interrupt vector bit to target status and mask registers.

## Dependencies

- Includes `<linux/kernel.h>`, `<linux/types.h>`, and `qlcnic_hw.h`.
- Assumes hardware address bases and constants from `qlcnic_hw.h`, such as PCI/CRB address spaces used by these macros.
- Consumed by C files that provide actual register read/write primitives and chip-generation logic.

## Integration Points

- `qlcnic_ctx.c` uses CDRP mailbox offsets, address split helpers, function/opmode constants, and eSwitch/VLAN mode constants.
- `qlcnic_ethtool.c` uses diagnostic register addresses, link-state macros, port mode constants, WOL registers, NIU pause helpers, PHY helpers, and interrupt-state registers.
- `qlcnic_83xx_init.c` uses device-state, NPAR, firmware error, timeout, and type constants during IDC and reset recovery.
- `qlcnic_83xx_vnic.c` uses NPAR state and function opmode constants while enabling/disabling vNIC mode.

## Risks

- These macros encode hardware ABI. Incorrect register addresses or bit positions can break mailbox commands, interrupts, pause control, WOL, link reporting, or firmware recovery.
- Many macros mutate their argument, such as pause-control setters/clearers. Callers must pass lvalues and understand side effects.
- The file defines custom `BIT_*` constants instead of using the kernel `BIT()` macro, so changes must preserve exact numeric values.
- Address composition macros depend on included base constants and window sizes; mismatches with hardware generation can produce valid-looking but wrong MMIO addresses.
- Timeout constants and device-state values are shared across recovery paths, so changing them alters reset behavior globally.

## Test/Build Signals

- Build signal: all consumers should compile without duplicate or missing hardware constants, especially mailbox register offsets and link/pause macros.
- Runtime mailbox signal: successful CDRP commands indicate `QLCNIC_CDRP_*` and address-splitting helpers match firmware expectations.
- Runtime ethtool signal: sane link speed/state, WOL, pause, and register dump values indicate register definitions are aligned with hardware.
- Runtime recovery signal: IDC state transitions, heartbeat checks, and firmware error decoding depend on the state/error constants here.
