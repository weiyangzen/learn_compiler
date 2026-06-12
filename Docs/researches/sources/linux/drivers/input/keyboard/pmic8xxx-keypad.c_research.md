# Research: sources/linux/drivers/input/keyboard/pmic8xxx-keypad.c

## Purpose
Qualcomm PMIC8xxx keypad matrix driver for PM8058/PM8921-style PMICs. It configures matrix scan timing, reads recent/old key state registers, detects ghost keys, and reports matrix events.

## Important APIs and Data Structures
`struct pmic8xxx_kp` stores matrix size, input, parent regmap, sense/stuck IRQs, keycodes, device, current and stuck states, and cached control register. Register macros define keypad control, scan timing, test, and recent/old data registers.

## Control Flow
Probe parses matrix properties, validates size, gets parent regmap and two IRQs, builds keymap, initializes state arrays to released, programs control/timing registers from DT properties, requests sense and stuck IRQs, reads the control register, registers input, and configures wakeup. Open sets the keypad-enable bit; close clears it. Sense IRQ reads event counter bits, performs synchronous read mode, reads recent and sometimes old matrix arrays, detects ghosts for single events, reports changed states, and updates cached state. Stuck IRQ blindly reads old/recent data and reports changes against stuck state.

## Dependencies
Depends on parent PMIC regmap, platform IRQs, OF matrix and timing properties, input matrix helpers, any-context IRQs, delays based on 32 kHz clock, and PM sleep ops.

## Integration Points
Platform driver `pm8xxx-keypad`, compatibles `qcom,pm8058-keypad` and `qcom,pm8921-keypad`. Input lifecycle controls hardware enablement.

## Risks
Synchronous read sequencing is timing-sensitive. Ghost detection suppresses reports instead of treating them as errors. Timing properties have strict power-of-two/multiple constraints. Only the sense IRQ is wake-enabled.

## Test and Build Signals
Validate timing property bounds, register programming order, one/two/lost event paths, ghost detection, stuck IRQ behavior, open/close enable bits, and wake/non-wake suspend paths.
