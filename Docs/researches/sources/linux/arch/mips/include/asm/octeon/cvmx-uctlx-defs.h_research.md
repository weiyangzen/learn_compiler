# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-uctlx-defs.h

## Purpose
`cvmx-uctlx-defs.h` defines the USB controller transport-layer and PHY control CSRs for Octeon, covering clock/reset, EHCI/OHCI DMA behavior, interrupt causes, FIFO watermarks, and UPHY tuning/BIST state.

## Important APIs/data structures
- Address macros span controller reset and state (`CLK_RST_CTL`, `IF_ENA`), interrupt control (`INT_ENA`, `INT_REG`), DMA/cache policy (`EHCI_CTL`, `OHCI_CTL`), timeouts (`ERTO_CTL`, `ORTO_CTL`), FIFO watermark (`PPAF_WM`), and PHY registers (`UPHY_CTL_STATUS`, `UPHY_PORTX_CTL_STATUS`).
- `cvmx_uctlx_clk_rst_ctl` is the central sequencing register with host reset, PHY reset/POR, refclock select/divide, clock divider enable/reset, and BIST start/clear bits.
- `cvmx_uctlx_ehci_ctl` and `ohci_ctl` configure L2 cache interaction and address-extension behavior for host controllers.
- `cvmx_uctlx_int_ena/reg` define overflow/push/pop interrupt causes.
- `cvmx_uctlx_uphy_*` unions expose BIST state and per-port analog tuning fields.

## Control flow
- This header is declarative; runtime code typically sequences USB bring-up by programming `CLK_RST_CTL`, observing PHY/BIST state, configuring EHCI/OHCI DMA/cache policy, enabling the interface, and then unmasking interrupts.
- Timeout and FIFO threshold registers are supporting controls for runtime reliability and resource management.

## Dependencies
- Requires `CVMX_ADD_IO_SEG()` and common integer/endian definitions.

## Integration points
- Used by Octeon USB host-controller initialization code and any platform PHY tuning path.
- Integrates with the higher-level Octeon platform helpers in `octeon.h`, such as `octeon_usb_is_ref_clk()`.

## Risks
- Reset and analog tuning fields are hardware-sensitive; incorrect values can keep the PHY or host controller unusable.
- EHCI/OHCI cache-policy controls affect DMA coherency and address generation, so misconfiguration can produce subtle data corruption.
- Interrupt cause names are low-level FIFO/resource signals; callers need a clear policy for overflow and push/pop fault handling.

## Test/build signals
- Header-only register map with no built-in validation.
- No USB controller build or hardware exercise was run in this task.
