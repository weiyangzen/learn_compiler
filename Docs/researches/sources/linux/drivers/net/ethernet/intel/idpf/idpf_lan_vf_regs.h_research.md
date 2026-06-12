# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_lan_vf_regs.h

## Purpose
`idpf_lan_vf_regs.h` defines VF-facing register offsets and bit masks for reset status, VF mailbox queues, Tx/Rx tail registers, interrupt control, interrupt throttle registers, PBA clear, admin queue interrupt enablement, and RSS hash configuration registers.

## Important APIs/Data Structures
This header is macro-only. Important groups include `VFGEN_RSTAT` reset status, `VF_ATQ*` and `VF_ARQ*` mailbox queue registers, normal and extended Tx/Rx queue tail macros (`VF_QTX_TAIL`, `VF_QTX_TAIL_EXT`, `VF_QRX_TAIL`, `VF_QRX_TAIL_EXT`, `VF_QRXB_TAIL`), interrupt dynamic control macros (`VF_INT_DYN_CTL0`, `VF_INT_DYN_CTLN`, `VF_INT_DYN_CTLN_EXT`), multiple ITR layout formulas (`VF_INT_ITRN`, `VF_INT_ITRN_64`, `VF_INT_ITRN_2K`), and RSS configuration registers (`VF_QF_HENA`, `VF_QF_HKEY`, `VF_QF_HLUT`).

## Control Flow
There is no executable control flow. Device-specific VF register operations expand these macros to compute BAR-relative MMIO offsets for mailbox setup, queue doorbells, interrupt programming, RSS configuration, and reset status polling.

## Dependencies
The macros require bit helpers such as `BIT()` and `GENMASK()` from includers. `idpf_main.c` directly includes this header for VF/PF detection by probing the VF mailbox register window.

## Integration Points
`idpf_main.c` uses `VF_ARQBAL` in `idpf_get_device_type()` to detect class-code devices by testing whether the VF mailbox BAR location is writable. VF device operations use this header to map static mailbox/reset regions and initialize interrupt register descriptors. Queue setup and datapath code rely on tail register offsets initialized from these definitions.

## Risks
VF interrupt throttle register spacing varies by vector scale (16, 64, 2k), so selecting the wrong ITR formula can program unrelated registers. The device-type probing flow writes a test value to `VF_ARQBAL`; this relies on the target BAR behavior cleanly distinguishing PF from VF. Register offsets are hardware ABI and must not be adjusted without matching device documentation and operation callbacks.

## Test/Build Signals
Build signals are clean inclusion by VF/PF detection and VF register-op code. Runtime signals include correct VF detection, successful VF mailbox initialization, queue tail writes that advance traffic, interrupts firing on all negotiated vector layouts, and RSS key/LUT programming through the VF register window where supported.
