# Research: sources/linux/include/linux/mfd/intel_soc_pmic_mrfld.h

## Purpose
This header defines Basin Cove/Merrifield Intel SoC PMIC register and IRQ bit definitions, including revision decoding, top-level interrupt blocks, per-block IRQ/mask registers, and charger/ADC/power-button event bits.

## Important APIs/Data Structures
Macro families include `BCOVE_ID` revision/vendor fields and extraction helpers, level-1 IRQ/mask registers, per-block IRQ registers for power button, TMU, thermal, BCU, ADC, charger, GPIO, and critical events, and corresponding mask/status registers. Bit constants describe level-1 interrupt sources, power/USB buttons, ADC events, battery/charger alerts, VBUS/DC/battery/USB-ID detection, and other PMIC events.

## Control Flow
The parent PMIC IRQ code reads level-1 status, dispatches to chained per-block IRQ handlers, masks or unmasks block interrupts, and exposes child events for buttons, ADC, charger, thermal, GPIO, and critical faults.

## Dependencies
It includes Linux bitfield helpers through `GENMASK` and `BIT` usage in the including context. It has no structs or functions.

## Integration Points
Basin Cove PMIC core and child drivers include this file for IRQ-domain setup and event interpretation. It complements the generic `intel_soc_pmic` parent state.

## Risks
The interrupt hierarchy is multi-level; mask/status register mismatches can lose events or cause interrupt storms. Revision decoding helpers assume the documented bit layout. Charger and critical events often require prompt handling, so missing bits can affect power safety.

## Test/Build Signals
Build signal is compilation of Merrifield/Basin Cove PMIC drivers. Runtime signals include correct revision/vendor readout, level-1 IRQ dispatch, button/ADC/charger event delivery, and reliable mask/ack behavior across chained IRQ blocks.
