# Research: sources/linux/sound/soc/soc-ops-test.c

## Purpose
`soc-ops-test.c` is a KUnit suite for generic ASoC mixer control helpers in `soc-ops.c`. It validates info callbacks and get/put accessors for normal volume controls and SX volume controls across single, double-shift, and double-register layouts.

## Important APIs/Data Structures
- `enum soc_ops_test_control_layout` models single-register, double-shift, and double-register control layouts.
- `struct info_test_param` stores expected `snd_ctl_elem_info` output for an info callback.
- `struct access_test_param` stores control input, expected register masks/values, expected return code, and mixer-control metadata.
- `TEST_MC`, `ITEST`, and `ATEST` macros generate the parameter matrix.
- `soc_ops_test_priv` owns a fake `struct snd_soc_component` and cached regmap used by the tests.
- The KUnit suite is named `soc-ops` and uses `KUNIT_CASE_PARAM()` for info and access parameter sets.

## Control Flow
`soc_ops_test_init()` allocates private state, registers a KUnit device, creates a regmap with a mock bus, switches regmap to cache-only mode, and attaches the regmap to a fake ASoC component. Mock bus operations fail the test if hardware IO is attempted, ensuring all operations stay in cache.

The info test builds a synthetic `struct snd_kcontrol`, copies the test control name into `kctl.id.name`, calls the selected `snd_soc_info_*` function, and compares type, count, min, and max to the expected result. The access test initializes two registers, writes requested control values through the selected `snd_soc_put_*` function, checks the resulting register cache against expected masks and values, then reads back with `snd_soc_get_*` and verifies the control value round trip.

## Dependencies
- KUnit core and KUnit device helpers.
- Linux regmap with flat cache mode.
- ALSA control and ASoC component/control data structures.
- The tested functions exported in `soc-ops.c`, especially `snd_soc_info_volsw`, `snd_soc_get_volsw`, `snd_soc_put_volsw`, `snd_soc_info_volsw_sx`, `snd_soc_get_volsw_sx`, and `snd_soc_put_volsw_sx`.

## Integration Points
- The suite verifies behavior expected by codec drivers and topology-created controls that use `struct soc_mixer_control`.
- It indirectly protects user-visible ALSA mixer metadata and register programming behavior.
- It complements `soc-topology.c`, which binds topology controls to the same ops.

## Risks
- The tests focus on `volsw` and `volsw_sx`; enum, bytes, multi-register XR/SX, and strobe helpers are not covered here.
- Expected error values depend on the negative errno returned by validation, so changes to validation ordering can affect tests.
- The fake component initializes only the fields needed by the tested paths; it is not a full ASoC component model.
- The table-driven matrix is large and easy to extend incorrectly if masks, control values, and expected register values are not kept aligned.

## Test/Build Signals
- Build requires KUnit, regmap, ALSA control, and ASoC component support.
- Passing tests should report the `soc-ops` KUnit suite with parameterized `soc_ops_test_info` and `soc_ops_test_access` cases.
- Any unexpected real bus access fails immediately through the mock regmap bus callbacks.
