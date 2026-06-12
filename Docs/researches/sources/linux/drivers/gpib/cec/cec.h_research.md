# Research: sources/linux/drivers/gpib/cec/cec.h

## Purpose
- Defines private state and register-spacing constants for the CEC PCI GPIB driver.
- Captures the relationship between a PLX9052 PCI bridge and an NEC7210-compatible GPIB controller.

## Important APIs/Data Structures
- `struct cec_priv` embeds `struct nec7210_priv`, stores the PCI device, PLX I/O base, and IRQ.
- `cec_reg_offset` defines the spacing between consecutive NEC7210 registers.
- Includes `nec7210.h`, `gpibP.h`, and `plx9050.h` for controller, GPIB core, and bridge definitions.

## Control Flow
- This header has no executable flow.
- The CEC driver implementation uses the structure during attach, interrupt setup, register access, and detach.

## Dependencies
- Depends on NEC7210 common controller support, GPIB core private definitions, and PLX bridge register definitions.
- Assumes PCI and I/O port resources are managed by the implementation file.

## Integration Points
- Provides the private contract for the CEC PCI board driver.
- Embeds NEC7210 state so the common helper can implement IEEE-488 protocol operations.

## Risks
- Register offset mistakes would break all NEC7210 register access for the board.
- The header stores raw I/O base and IRQ state, so attach/detach code must keep resource lifetime balanced.

## Test/Build Signals
- Compile coverage through the CEC driver checks this header.
- Runtime signals are successful NEC7210 initialization, PLX interrupt routing, and clean resource teardown.
