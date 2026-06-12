# Research: sources/linux/sound/soc/soc-card-test.c

## Purpose
This file is a KUnit test suite for `snd_soc_card_get_kcontrol()`. It constructs a minimal ASoC card, registers test controls, verifies lookup behavior, and tears the card down.

## Important APIs/Data Structures
- `struct soc_card_test_priv` stores the test device and card.
- `test_card_controls[]` defines twelve simple controls with plain and left/right-prefixed names.
- `test_snd_soc_card_get_kcontrol()` is the main test case.
- `soc_card_test_case_init()` and `soc_card_test_case_exit()` manage card/device lifecycle.
- `soc_card_test_suite` registers the KUnit suite named `soc-card`.

## Control Flow
Init allocates test private data and a card, registers a KUnit device, initializes card fields, and calls `snd_soc_register_card()`. The test adds all test controls, looks each up by name, checks that the underlying mixer-control shift matches the expected index, then checks several invalid names and `NULL`. Exit unregisters the card and releases the test device.

## Dependencies
Depends on KUnit, KUnit device helpers, ASoC control/card APIs, and the `snd_soc_card_get_kcontrol()` implementation in `soc-card.c`.

## Integration Points
The test directly validates the exported card-control lookup API used by component helpers such as `snd_soc_component_get_kcontrol()` in `soc-component.c`.

## Risks
The test only covers successful registration of simple SOC_SINGLE controls and name lookup; it does not exercise prefixed component lookup, duplicate names, or card registration failures beyond init error returns. It gets an extra device reference and releases it in init failure/exit paths.

## Test/Build Signals
Build requires KUnit and ASoC test configuration. Runtime pass criteria are all KUnit expectations in the `soc-card` suite, especially non-NULL lookup for every control and NULL lookup for invalid names.
