# Research: sources/linux/drivers/usb/host/octeon-hcd.h

## Purpose

`octeon-hcd.h` defines the Octeon USB host-controller register address macros and bitfield unions used by `octeon-hcd.c`. It is a hardware-description header, not a standalone driver. Its main job is to give the C driver named accessors for USBC host/core registers, USBN clock/PHY registers, host-channel registers, FIFO sizing/status registers, root-port state, and interrupt/status masks.

## Important APIs and Data Structures

- `CVMX_USBCXREG1()` and `CVMX_USBCXREG2()` generate IO-segment addresses for global and per-channel USBC registers. They are parameterized by USB block ID and, for channel registers, channel offset.
- `CVMX_USBNXREG1()` and `CVMX_USBNXREG2()` generate USBN register addresses for clock, PHY/control, and DMA pointer registers.
- Register address macros include `CVMX_USBCX_GAHBCFG`, `GINTSTS`, `GINTMSK`, `GUSBCFG`, `GRSTCTL`, `GRXSTSPH`, `HCFG`, `HFNUM`, `HPRT`, `HAINT`, `HAINTMSK`, `HCCHARX`, `HCINTX`, `HCINTMSKX`, `HCSPLTX`, `HCTSIZX`, `HPTXSTS`, and USBN clock/DMA/control registers.
- Each `union cvmx_*` wraps a raw `u32` or `u64` value and an `s` struct of named bitfields. The file relies on `__BITFIELD_FIELD()` from `<asm/bitfield.h>` for endian-correct layout.
- Key USBC unions:
  - `cvmx_usbcx_gahbcfg`: DMA enable, AHB burst, FIFO-empty levels, global interrupt mask.
  - `cvmx_usbcx_gintmsk` and `cvmx_usbcx_gintsts`: global USB interrupt enable/status fields.
  - `cvmx_usbcx_grstctl`: core reset and FIFO flush controls.
  - `cvmx_usbcx_grxstsph`: RX FIFO packet status.
  - `cvmx_usbcx_gusbcfg`: USB turnaround, PHY and timeout configuration.
  - `cvmx_usbcx_hccharx`: per-channel endpoint characteristics and channel enable/disable.
  - `cvmx_usbcx_hcintx` and `cvmx_usbcx_hcintmskx`: per-channel interrupt status and masks.
  - `cvmx_usbcx_hcspltx`: split-transaction hub, port, complete-split, and transaction-position fields.
  - `cvmx_usbcx_hctsizx`: transfer size, packet count, PID, and ping fields.
  - `cvmx_usbcx_hprt`: host-port connection, enable, reset, power, speed, and overcurrent state.
- Key USBN unions:
  - `cvmx_usbnx_clk_ctl`: reference clock selection, reset, divider, enable, and PHY clock controls.
  - `cvmx_usbnx_usbp_ctl_status`: PHY/host-mode control and status fields.

## Control Flow

This header has no runtime control flow. It shapes control flow in `octeon-hcd.c` by allowing read-modify-write operations on individual hardware fields. The driver reads a register into a union, modifies `union.s.<field>`, then writes the raw integer back. The `USB_SET_FIELD32()` helper in the C file depends directly on these union names and field names.

Address macros also encode how the driver chooses between Octeon USB block 0 and 1 and between the eight host channels. Any control path that initializes clocks, configures FIFOs, starts channels, polls interrupts, handles root-port changes, or services non-DMA FIFO data uses this header.

## Dependencies

The header depends on:

- Fixed-width kernel integer types such as `u32` and `u64`.
- `CVMX_ADD_IO_SEG()` and Octeon IO address conventions from platform headers included by users of this header.
- `<asm/bitfield.h>` for `__BITFIELD_FIELD()`.
- The Octeon hardware manuals that define the exact register offsets and bit semantics reflected in the comments.

It does not include Linux USB core APIs directly and does not declare exported functions.

## Integration Points

- Integrated by `octeon-hcd.c` for all direct hardware access.
- Register macros map platform resources to absolute CVMX IO-segment addresses rather than using only an ioremapped base pointer.
- DMA pointer registers `CVMX_USBNX_DMA0_INB_CHN0` and `CVMX_USBNX_DMA0_OUTB_CHN0` are used by both DMA and non-DMA FIFO emulation paths to track per-channel transfer addresses.
- Host-channel definitions connect the scheduler's internal pipe/channel model to hardware channel programming.
- Root-hub emulation depends on `cvmx_usbcx_hprt` to translate hardware port bits into USB hub status bits.

## Risks

- Bitfield layout is architecture-sensitive; incorrect `__BITFIELD_FIELD()` handling would corrupt register programming.
- Register address macros embed Octeon-specific high physical addresses and block-ID offsets. A wrong block ID or offset would direct reads/writes to the wrong controller or channel.
- Hardware fields with write-one-to-clear or reserved semantics must be used carefully by the C driver. This header exposes the bits but does not enforce safe write patterns.
- The unions are tightly coupled to `USB_SET_FIELD32()` and the C file's field names; renaming or reshaping fields breaks compilation.
- Comments document many "software should set" requirements, but the header cannot enforce them. Initialization correctness depends on the C driver following those documented values.

## Test and Build Signals

- Build signals: successful compilation of `octeon-hcd.c` with no missing union fields or register macros is the primary validation.
- Static review signals: field widths should sum to 32 or 64 bits per union and reserved fields should preserve documented positions.
- Runtime signals: stable controller initialization, correct host-channel interrupt decoding, valid root-port status, and working FIFO/DMA address updates indicate the address and bitfield definitions match the hardware.
- Hardware-specific validation is required because most errors in this header appear as failed reset, broken enumeration, invalid speed detection, stuck channels, or interrupt storms rather than ordinary unit-test failures.
