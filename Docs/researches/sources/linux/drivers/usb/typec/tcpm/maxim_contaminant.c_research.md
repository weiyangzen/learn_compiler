# Research: sources/linux/drivers/usb/typec/tcpm/maxim_contaminant.c

## Purpose
This file implements contaminant detection support for Maxim TCPCI-based Type-C controllers. It measures CC and SBU resistance through vendor ADC/comparator registers and decides whether CC toggling should be treated as water/contaminant rather than a real attach.

## Important APIs/Data Structures
- `enum fladc_select` names ADC channels and scales for CC1, CC2, SBU1, and SBU2.
- `max_contaminant_read_adc_mv()` selects a channel, enables ADC, waits for conversion, reads FLADC status, and converts raw values.
- `max_contaminant_read_resistance_kohm()` configures 1 uA current sources and returns inferred resistance.
- `max_contaminant_detect_contaminant()` performs the multi-channel measurement and comparator heuristic.
- `max_contaminant_is_contaminant()` is the exported decision function called by the Maxim TCPCI core.

## Control Flow
The public function reads CC and power control state, ignores active toggling unless already contaminant-detected, optionally waits through debounce, and when both CC pins are open temporarily forces role control for measurement. Detection reads CC/SBU resistance, checks comparators, sets `chip->contaminant_state` to `NOT_DETECTED`, `DETECTED`, or `SINK`, restores or adjusts role control, and enables either dry detection or normal toggling.

## Dependencies
It depends on Maxim vendor register definitions and `struct max_tcpci_chip` from `tcpci_maxim.h`, TCPCI register macros from `linux/usb/tcpci.h`, TCPM/Type-C types, regmap, sleeps, and bitfield helpers.

## Integration Points
The Maxim TCPCI core can assign this logic to its contaminant check hook so generic `tcpci.c` can ask the vendor driver whether CC handling should be intercepted. It directly mutates TCPC role/control registers before returning `cc_handled`.

## Risks
Detection is timing-sensitive and depends on fixed sleep windows, ADC calibration constants, and threshold assumptions of 1000 kOhm for CC and SBU. Several cleanup paths attempt to restore role control, but errors during intermediate writes may leave the chip in measurement-oriented state. The enum name `contamiant_state` is misspelled in the shared header but used consistently. Dry-detection mode intentionally suppresses normal toggling while contaminant is present.

## Test/Build Signals
Build requires the Maxim composite module to link this file with the core. Runtime validation should cover clean open CC, real sink attach, wet/contaminated CC/SBU, dry recovery back to toggling, and correct `cc_handled` behavior across debounce and disconnect paths.
