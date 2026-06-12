# Research: sources/linux/arch/mips/alchemy/common/usb.c

## Purpose
This file centralizes USB block bring-up, shutdown, and suspend/resume state management for Alchemy SoCs. It hides substantial per-SoC differences between Au1000/Au1550 OHCI-only hardware, Au1200's shared USB configuration register, and Au1300's multi-block DWC-style controller.

## Important APIs/Data Structures
- Public API: `alchemy_usb_control(int block, int enable)`, exported GPL-only.
- SoC-specific helpers: `au1000_usb_control`, `au1200_usb_control`, `au1300_usb_control`.
- PM support uses `alchemy_usb_pmdata[]`, `alchemy_usb_suspend()`, `alchemy_usb_resume()`, and a registered `syscore_ops` instance.
- Internal synchronization is provided by `alchemy_usb_lock`.

## Control Flow
At boot, `alchemy_usb_init()` selects the current CPU type, performs the appropriate hardware initialization, and registers syscore suspend/resume hooks if initialization succeeded. Runtime clients call `alchemy_usb_control()`, which serializes access and dispatches to the CPU-specific enable or disable path. Au1000/Au1550 code validates and programs the 48 MHz USB host clock, toggles OHCI clock and enable bits, and waits for reset-done. Au1200 code manipulates the monolithic `USBCFG` register, including PHY PLL sharing between EHCI and UDC. Au1300 code manages separate OHCI0/OHCI1/EHCI/UDC/OTG control bits, USB PHY power, interrupt enables, and coherent SBUS settings. During suspend/resume, the syscore callbacks save minimal routing/control state, reinitialize controller accessibility on resume, and restore routing registers such as Au1200 OTG port mux or Au1300 port-2 routing.

## Dependencies
- Linux clock framework, syscore PM framework, MMIO accessors, and spinlocks.
- Alchemy CPU identification and register definitions from `<asm/mach-au1x00/au1000.h>`.
- External `usbh_clk`, `psc*`-style clock providers for older SoCs.

## Integration Points
Board files and device drivers call `alchemy_usb_control()` instead of open-coding register pokes. The registered syscore PM hook ensures USB state is re-established before later driver resume stages attempt MMIO access.

## Risks
- Hardware sequencing is delicate: older OHCI blocks require precise clock/reset ordering, while Au1200 and Au1300 have shared PLL/PHY state across multiple blocks.
- The file uses undocumented bits (`USBCFG_UNKNOWN`, read combining, coherent access flags) that are preserved by convention rather than explained by hardware docs.
- Suspend support saves only selected registers, so firmware or board code that changes additional USB routing state may not survive resume.

## Test/Build Signals
- Build signals include `arch_initcall(alchemy_usb_init)` linking and presence of the clock framework.
- Runtime signals include successful host/device enumeration, correct OTG/PHY behavior, and working suspend/resume across supported SoCs.
- Failures usually appear as missing USB clocks, inaccessible MMIO, or resume-time controller lockups.
