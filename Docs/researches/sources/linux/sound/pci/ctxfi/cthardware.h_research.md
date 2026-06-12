# Research: sources/linux/sound/pci/ctxfi/cthardware.h

## Purpose

`cthardware.h` defines the generic hardware abstraction for Creative X-Fi chips. It enumerates chip/model/input types, card capabilities, card configuration, the large `struct hw` method table, factory functions, bitfield helpers, and common IRQ bit masks.

## Important APIs and Data Structures

- `enum CHIPTYP` distinguishes `ATC20K1`, `ATC20K2`, and none.
- `enum CTCARDS` lists supported 20K1 and 20K2 model families.
- `enum ADCSRC` names ADC source selections such as mic, line, video, aux, and digital.
- `struct card_conf` passes VM page-table physical address, reference sample rate, and master sample-rate multiplier to hardware init/resume.
- `struct capabilities` reports optional digit I/O switch, dedicated mic/RCA, output switch, and mic-source switch.
- `struct hw` contains card lifecycle, PM, ADC/source controls, capabilities, SRC/SRCIMP/AMIXER/DAIO operation hooks, timer hooks, IRQ callback, PCI/card fields, I/O mappings, chip type, and model.
- IRQ bit macros define PLL, forced, timer, PCI, UART, GPI, mixer, DAI, transport, DSP, and SRC interrupt bits.

## Control Flow

The header defines the backend contract. Chip-specific files instantiate `struct hw` presets with register-specific implementations. Resource managers and ATC code call through those hooks without knowing 20K1 or 20K2 register layouts.

## Dependencies

The header depends on Linux types and PCI declarations and ALSA core declarations. Backend and higher-level source files must include it consistently to share the same method-table layout.

## Integration Points

`cthardware.c` creates/destroys `struct hw` instances. `cthw20k1.c` and `cthw20k2.c` fill the callbacks. `ctsrc`, `ctamixer`, `ctdaio`, `cttimer`, and `ctatc` consume the callbacks for resource control and card lifecycle.

## Risks

The method table is large and manually wired; missing or swapped callbacks can fail at runtime in unrelated code. Some operations are optional by hardware capability but not represented as nullable in all consumers. IRQ callback data must remain valid while IRQs are enabled. PM callbacks exist only under `CONFIG_PM_SLEEP`.

## Test and Build Signals

Build signals are clean compilation of all consumers after any table change. Runtime signals include successful hardware init, working SRC/mixer/DAIO/timer paths through the abstraction, correct capabilities in ALSA controls, and no null function-pointer faults.
