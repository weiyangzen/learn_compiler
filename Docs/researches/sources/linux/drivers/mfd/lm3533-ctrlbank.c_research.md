# Research: sources/linux/drivers/mfd/lm3533-ctrlbank.c

## Purpose
This file provides shared LM3533 control-bank helpers for child drivers. It abstracts register offsets for enabling banks, setting full-scale current, brightness, and PWM input masks.

## Important APIs/Data Structures
`struct lm3533_ctrlbank` supplies the bank ID, parent `struct lm3533`, and device pointer. The helper `lm3533_ctrlbank_get_reg()` computes per-bank register addresses from base registers plus bank ID. Public APIs include enable/disable, max-current set, brightness get/set, and PWM get/set.

## Control Flow
Each function validates input where needed, computes the target register or bit mask from the control-bank ID, calls the parent LM3533 regmap helper, and logs an error on write/read failure.

## Dependencies
It depends on exported helpers from `lm3533-core.c` and the LM3533 public MFD header.

## Integration Points
Backlight and LED child drivers use these helpers to operate their assigned control banks without duplicating register layout logic.

## Risks
The helpers assume bank IDs are valid for the caller. Current and PWM validation catches out-of-range values, but bad IDs would address unintended registers.

## Test/Build Signals
Build signals include exported GPL symbols resolving in LM3533 child modules. Runtime validation includes expected brightness/current/PWM register changes for each bank and error logs only on regmap failures.
