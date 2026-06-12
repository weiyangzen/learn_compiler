# Research: sources/linux/sound/soc/sof/ipc4-fw-reg.h

## Purpose
`ipc4-fw-reg.h` defines the ABI layout for the IPC4 firmware information/register memory window. Driver code reads this shared window to discover firmware status, pipeline stream offsets, peak-volume state, and link-position data used for PCM pointer and delay reporting.

## Important APIs/data structures
- `SOF_IPC4_INVALID_STREAM_POSITION` marks invalid pipeline stream start/end offsets.
- `struct sof_ipc4_pipeline_registers` stores `stream_start_offset` and `stream_end_offset` for host-output gateway pipelines.
- `struct sof_ipc4_peak_volume_regs` stores per-channel peak/current/target gain state for peak-volume instances.
- `struct sof_ipc4_llp_reading`, `sof_ipc4_llp_reading_extended`, and `sof_ipc4_llp_reading_slot` define link-position and wallclock readings.
- `struct sof_ipc4_fw_registers` is the top-level packed window layout containing ROM/FW status, ABI version, slave core state, pipeline slots, peak-volume slots, GPDMA/SoundWire LLP slots, and EVAD LLP slot.
- Constants define maximum slot counts and `SOF_IPC4_FW_REGS_ABI_VER`.

## Control flow
- This header has no executable control flow. It is consumed by implementation files that calculate offsets with `offsetof(struct sof_ipc4_fw_registers, field)` and read data from `sdev->fw_info_box.offset` via mailbox helpers.
- PCM setup checks `abi_ver` before enabling delay support.
- PCM pointer/delay code reads `pipeline_regs` and LLP slots to reconcile host and DAI counters.

## Dependencies
- Relies on kernel integer types, packing/alignment attributes, `ULLONG_MAX`, `GENMASK`, and related bit macros from included Linux headers in translation units.
- ABI consumers include `ipc4-pcm.c` and likely debug/telemetry code elsewhere in the SOF IPC4 stack.

## Integration points
- The memory layout is a driver/firmware contract. Firmware must populate the window with exactly this packed, 4-byte-aligned layout.
- `SOF_IPC4_FW_REGS_ABI_VER` is compared by host code before using newer fields.
- Slot constants constrain loops in code that scans pipeline and LLP data.

## Risks
- Any layout change without ABI version coordination can make host mailbox reads interpret wrong fields.
- Packed 64-bit fields are aligned to 4 bytes, so consumers must avoid assumptions about native 64-bit alignment.
- Slot limits are fixed; firmware reporting more pipelines or LLP slots than these constants would be invisible to the driver.
- Counter values wrap; consumers need common modulus handling, as done in PCM delay logic.

## Test/build signals
- Compile tests should verify all consumers agree on structure definitions and offsets.
- Runtime validation includes a firmware register ABI version at least `SOF_IPC4_FW_REGS_ABI_VER` and valid stream/LLP slot readings during playback.
- Delay reporting tests should exercise invalid stream positions, GPDMA LLP slots, SoundWire aggregated slots, and EVAD slot fallback.
