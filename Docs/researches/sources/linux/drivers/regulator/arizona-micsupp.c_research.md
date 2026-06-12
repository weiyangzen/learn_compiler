# Research: sources/linux/drivers/regulator/arizona-micsupp.c

## Purpose

`arizona-micsupp.c` registers the microphone supply regulator for Arizona and Madera audio codecs. It exposes MICVDD voltage, enable, and bypass controls and synchronizes the codec DAPM `MICSUPP` pin with the charge-pump state after regulator changes.

## Important APIs and Data Structures

- `struct arizona_micsupp` stores the regulator, regmap, DAPM context pointer, selected descriptor, parent device, default consumer/init data, and a work item.
- `arizona_micsupp_ops` wraps regmap enable/disable, voltage selector, and bypass helpers so successful state changes schedule DAPM update work.
- Descriptor variants `arizona_micsupp`, `arizona_micsupp_ext`, and `madera_micsupp` differ in voltage ranges, supply names, and register maps.
- Default init-data structures permit status, voltage, and bypass changes with standard voltage limits.
- `arizona_micsupp_check_cp()` reads enable/bypass state and forces or disables the ASoC DAPM `MICSUPP` pin.

## Control Flow

Arizona probe allocates state, gets the parent `struct arizona`, selects the standard or extended descriptor by chip type, sets the MICVDD consumer supply, and calls common init. Madera probe uses the Madera regmap and descriptor.

Common init initializes the work item, fills regulator config, optionally parses a `micvdd` child node for OF init data, defaults the hardware to regulated mode by clearing the bypass bit, registers the regulator, drops the OF node reference, and stores driver data.

Enable, disable, and set-bypass first perform the regmap operation, then schedule `check_cp_work` on success. The work item reads the charge-pump enable register and, when DAPM is available, forces `MICSUPP` enabled only when the regulator is enabled and not bypassed.

## Dependencies

- Parent Arizona or Madera MFD state, regmap, platform data, and DAPM context pointer.
- ASoC DAPM APIs from `<sound/soc.h>`.
- Optional OF child node `micvdd`.
- Regulator framework and platform-driver registration.

## Integration Points

- Registers platform drivers `arizona-micsupp` and `madera-micsupp`.
- Coordinates regulator state with codec audio routing through DAPM pin force/disable and `snd_soc_dapm_sync()`.
- Exposes `MICVDD` supply to codec microphone bias consumers.

## Risks

- There is no explicit remove callback cancelling `check_cp_work`; devm teardown and module unload paths must not race with queued work.
- The DAPM context is a pointer-to-pointer from the parent and may be NULL until audio components bind, so work must tolerate missing DAPM.
- Common init clears bypass mode unconditionally, which can override bootloader state.
- The source contains a duplicated assignment to `init_data->consumer_supplies`.
- Workqueue updates are asynchronous relative to regulator state changes, so DAPM may lag briefly.

## Test and Build Signals

- Built as Arizona/Madera microphone supply platform drivers with module aliases `platform:arizona-micsupp` and `platform:madera-micsupp`.
- Runtime validation should cover standard and extended voltage ranges, enable/disable/bypass transitions, DAPM present and absent cases, OF `micvdd` constraints, and unload/remove behavior with pending work.
