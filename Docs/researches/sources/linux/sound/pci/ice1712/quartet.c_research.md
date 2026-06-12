# Research: sources/linux/sound/pci/ice1712/quartet.c

## Purpose
This file implements Infrasonic Quartet support. It manages an AK4620 ADC/DAC pair through AKM helpers and GPIO SPI, an AK4113 S/PDIF receiver over I2C, CPLD/system/monitor external registers through GPIO strobes, custom clock source/rate behavior including word clock modes, monitoring and phantom power controls, virtual master volume, proc diagnostics, and EEPROM override data.

## Important APIs/data structures
- `struct qtet_spec` stores AK4113 state plus cached SCR, MCR, and CPLD register values.
- `struct qtet_kcontrol_private` maps a control bit to cached register get/set functions and optional enum text.
- GPIO constants define data pins, external register strobes, SPI chip selects, SCR/MCR/CPLD bit meanings, and AK4620 DFS/CKS bits.
- `qtet_rates[]`, `cks_vals[]`, and `qtet_rates_info` map supported internal rates to CPLD clock-select bits.
- `akm_qtet_dac` describes AK4620 DAC/ADC channels and rate callback.
- `qtet_controls[]` defines master mute, phantom power, analog input selection, PCM capture source selection, coax output source, and monitor routing controls.
- `snd_vt1724_qtet_cards[]` exports the board table.

## Control flow
`qtet_init()` switches the common VT1724 clock register into external-clock mode, allocates state, overrides common clock/rate callbacks, installs S/PDIF/pro open hooks, initializes SCR/MCR/CPLD cached registers, sets DAC/ADC counts, initializes AK4620 through AKM helpers, creates AK4113 with a change callback, creates proc diagnostics, and sets the initial rate to 44.1 kHz. Control callbacks update cached SCR/MCR/CPLD state through `reg_write()`. Rate changes use `qtet_set_rate()` to select internal CPLD clock bits, while `qtet_set_spdif_clock()` selects S/PDIF or word clock external modes.

## Dependencies
The file depends on common VT1724 I2C and GPIO callbacks, AKM4xxx helpers, AK4113 helpers, ALSA control/TLV/proc APIs, and `envy24ht.h` register definitions. It uses the common driver's external clock enumeration support and S/PDIF open hooks.

## Integration points
The common driver selects `snd_vt1724_qtet_cards`, calls `qtet_init`, then creates common PCM/control devices using the board's overridden clock functions. `ice->spdif.ops.open` and `ice->pro_open` point to `qtet_spdif_in_open()` so S/PDIF-slaved streams can be constrained to the detected AK4113 rate. AK4113 change notifications update AK4620 rate mode when S/PDIF is the selected external source.

## Risks
The board uses cached external-register state because SCR/MCR/CPLD are write-only through GPIO strobes; stale cache means controls no longer reflect hardware. Clock source handling supports three external modes, and `qtet_get_spdif_master_type()` returns `-1` for internal mode, so callers must handle that distinction. Phantom power sequencing is explicit and should not be reordered. GPIO direction/mask changes during register writes and SPI writes are broad and must be restored correctly.

## Test/build signals
Build signals include successful linkage with AK4113 and AKM helpers. Runtime signals include detection as `"Infrasonic Quartet"`, proc output for SCR/MCR/CPLD, working internal rate selection from 44.1 kHz to 192 kHz, S/PDIF and word-clock external clock controls, AK4113 capture controls, AK4620 playback/capture volumes, monitor routing controls, and safe phantom power switching.
