# Research: sources/linux/drivers/comedi/drivers/amplc_pci236.c

## Purpose

This file is the PCI-specific wrapper for the Amplicon PCI236 digital I/O board. It does not implement the 8255-style DIO behavior itself; instead it supplies PCI resource discovery and interrupt-control callbacks to the shared `amplc_pc236` support layer.

## Important APIs/Data Structures

- `pci236_intr_update_cb()` programs the PLX9052 interrupt-control register to enable or disable and clear local interrupt 1.
- `pci236_intr_chk_clr_cb()` checks whether the PLX9052 latched local interrupt status bit is asserted and clears it through the update callback.
- `static const struct pc236_board pc236_pci_board` binds the PCI236 board name and the two interrupt callback hooks expected by the shared implementation in `amplc_pc236.h`.
- `pci236_auto_attach()` performs PCI enablement, allocates `struct pc236_private`, records the PLX local configuration register base, and hands control to `amplc_pc236_common_attach(...)`.
- PCI integration is completed by `amplc_pci236_pci_probe()` and `module_comedi_pci_driver(...)`.

## Control Flow

- PCI probe matches Amplicon device ID `0x0009` and calls `comedi_pci_auto_config()`.
- `pci236_auto_attach()` logs the attached PCI function, allocates private state, selects `pc236_pci_board` as the active board description, enables PCI BARs, records BAR1 as the PLX9052 local-config-register base, and passes BAR2 plus IRQ information into `amplc_pc236_common_attach()`.
- During runtime, the common attach layer uses `pci236_intr_update_cb()` whenever it needs to arm or disarm interrupt generation.
- When interrupt-capable behavior is in use, the common layer can call `pci236_intr_chk_clr_cb()` to verify that local interrupt 1 caused the interrupt and to clear the latch before continuing.
- Detach is simple because this file delegates cleanup to `comedi_pci_detach`.

## Dependencies

- Comedi PCI support from `<linux/comedi/comedi_pci.h>`.
- Shared PCI236 logic from `"amplc_pc236.h"`, including `struct pc236_private`, `struct pc236_board`, and `amplc_pc236_common_attach()`.
- PLX9052 register definitions from `"plx9052.h"`.
- Kernel module and IRQ support.

## Integration Points

- This file integrates the generic `amplc_pc236` DIO implementation with PCI bus discovery and with the PLX9052 interrupt controller used on the PCI236 hardware.
- The common attach layer is the main downstream consumer; it receives the base I/O address, IRQ, shared-IRQ flag, and callback table from this file.
- Comedi sees the final subdevice layout only after `amplc_pc236_common_attach()` runs, so this source is effectively a hardware-transport adapter rather than a full feature implementation.

## Risks

- The file is thin, so most behavioral risk comes from supplying the wrong BARs or an incorrect interrupt-clear sequence to the shared implementation.
- Interrupt clearing is tied to PLX9052 latch semantics; changing the enable/disable bit mix could cause stuck interrupts or missed wakeups.
- Because subdevice behavior lives elsewhere, debugging a runtime problem from this file alone can be misleading unless the shared `amplc_pc236` layer is considered too.

## Test/Build Signals

- Build signal: the file must compile with the shared headers and register through `module_comedi_pci_driver(amplc_pci236_driver, amplc_pci236_pci_driver)`.
- Attach signal: successful probe should log `attach pci <device>` and complete `amplc_pc236_common_attach()` without BAR or IRQ errors.
- Runtime signal: if the board is wired for interrupt-driven external triggering, the PLX9052 interrupt latch should assert and clear through the provided callbacks.
- Failure signal: attach failures are most likely to appear during PCI enablement or common attach, not in extensive local logic here.
