# Research: sources/linux/drivers/pinctrl/pinctrl-equilibrium.h

## Purpose
This header defines register offsets, constants, helper macros, enums, and shared data structures for the Intel LGM/Equilibrium pinctrl driver. It is the contract between the driver implementation and the SoC pinpad/GPIO register layout.

## Important APIs/Data Structures
- Pinpad register offsets include mux base, pull-up/down enable, slew rate, drive current, open drain, and availability registers.
- GPIO register offsets include data input/output, direction, external interrupt controls, interrupt capture/control/enable/configuration, and set/clear registers.
- `PARSE_DRV_CURRENT()` extracts two-bit drive-current fields.
- IRQ trigger constants encode edge/level, single/both edge, and polarity.
- `funcs_util_ops` drives the DT function-building state machine in the C file.
- `struct gpio_irq_type`, `struct eqbr_pin_bank`, `struct eqbr_gpio_ctrl`, and `struct eqbr_pinctrl_drv_data` define IRQ, bank, GPIO-controller, and top-level driver state.

## Control Flow
There is no executable control flow in this header. The implementation uses the offsets and structures to discover banks, program pin mux/pad registers, configure GPIO chips, and program GPIO IRQ behavior.

## Dependencies
- Depends on Linux type definitions used by the including C file, including MMIO pointers, firmware node handles, gpio generic chip, pinctrl descriptor/device types, and raw spinlocks.
- Intended to be included by `pinctrl-equilibrium.c`.

## Integration Points
- Provides the register constants consumed by pinmux, pinconf, GPIO, and IRQ paths.
- Defines the shared state layout used across bank discovery, pinctrl registration, GPIO registration, and IRQ handling.
- The forward declaration for `struct fwnode_handle` supports GPIO controller firmware-node storage.

## Risks
- Register-offset mistakes affect multiple subsystems at once: pinmux, pad configuration, GPIO data/direction, and interrupts.
- `DRV_CUR_PINS` and `PARSE_DRV_CURRENT()` assume 16 pins per drive-current register with two bits per pin.
- Structure fields are tightly coupled to the implementation; layout or semantic changes require coordinated updates in the C file.

## Test/Build Signals
- Build signal is successful compilation of `pinctrl-equilibrium.c` and any future users of the header.
- Runtime validation is indirect through the C driver: mux writes, pinconf drive-current parsing, GPIO direction/value, bank availability, and IRQ programming all exercise definitions from this header.
