# Research: sources/linux/arch/mips/include/asm/sibyte/sb1250_genbus.h

## Purpose
This header defines the SB1250 generic-bus, PCMCIA, and GPIO register-field layouts. It captures how external chip-select windows are configured, how bus timing is programmed, how bus errors are reported, and how GPIO interrupt types are encoded.

## Important APIs/Data Structures
The main exported families are:
- Generic-bus region configuration, size, address, and timing fields (`S_IO_*`, `M_IO_*`, `V_IO_*`, `G_IO_*`).
- Interrupt-status bits for chip-select, timeout, parity, and coherency faults.
- Output-drive and slew-control fields for generic-bus pins.
- PCMCIA configuration/status fields.
- GPIO interrupt-type encodings such as `K_GPIO_INTR_*` and `V_GPIO_INTR_ATYPEX(...)`.

The file models a set of register layouts, not C data structures.

## Control Flow
The implied programming sequence is:
1. Configure each generic-bus region’s width, ready handling, parity, and burst mode.
2. Program region size and start address.
3. Tune timing windows for ALE, CS, read, write, and idle cycles.
4. Configure PCMCIA and GPIO behavior where applicable.
5. Inspect interrupt-status fields during error handling.

Compile-time control flow is also important. Several features, including burst enable, early chip-select, synchronized ready handling, and some PCMCIA fields, only exist on later SB1250 passes, 112x parts, or BCM1480-family chips.

## Dependencies
The header depends directly on `asm/sibyte/sb1250_defs.h` for bitfield helpers and feature gating.

## Integration Points
This file integrates with:
- Register-address headers that supply the generic-bus, PCMCIA, and GPIO register offsets.
- Board headers such as `bigsur.h`, which assign concrete chip-select windows and GPIO-based ready interrupts to external devices.
- Driver or platform code that needs to program external flash, IDE, PCMCIA, or miscellaneous generic-bus-attached peripherals.

## Risks
- Bus timing fields are hardware-sensitive. An apparently minor value change can break attached devices outright.
- Feature-gated fields mean a timing or PCMCIA recipe may not be portable across pass levels.
- The GPIO interrupt-type API is compact but not self-validating; invalid combinations remain possible.
- The namespace is broad enough that generic-bus, PCMCIA, and GPIO concerns can be mixed accidentally in one code path.

## Test/Build Signals
Expected signals are:
- Successful compile of board-support code that programs generic-bus windows and GPIO interrupts.
- Coverage under different feature masks so later-pass-only timing and burst symbols are exercised.
- Runtime confirmation that external chip-select devices respond correctly and that GPIO/PCMCIA status bits behave as expected.
