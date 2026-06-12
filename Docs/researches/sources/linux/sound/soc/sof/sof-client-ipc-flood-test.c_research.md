# Research: sources/linux/sound/soc/sof/sof-client-ipc-flood-test.c

## Purpose
Implements an auxiliary SOF client that exposes debugfs IPC flood tests for measuring IPC response time under repeated messages.

## Important APIs/Data Structures
Defines `struct sof_ipc_flood_priv`, debugfs files `ipc_flood_count` and `ipc_flood_duration_ms`, and auxiliary driver `snd_sof.ipc_flood`.

## Control Flow
Open rejects crashed firmware and pins debugfs. Write parses either count or duration based on file aux number, clamps to maximums, resumes runtime PM, boots DSP if needed, sends repeated `SOF_IPC_TEST_IPC_FLOOD` messages, records min/max/average response time, then autosuspends. Read returns the last result buffer.

## Dependencies
Depends on SOF client API, debugfs, auxiliary bus, runtime PM, IPC test command definitions, and user-copy helpers.

## Integration Points
Registered as a SOF auxiliary client and placed under the parent SOF debugfs root. Backward-compatible symlinks are created for client instance zero.

## Risks
Flooding is bounded but still stresses firmware and IPC transport. Result buffer updates are not deeply synchronized against concurrent readers/writers. Firmware crash state prevents open but not every race after open.

## Test/Build Signals
Builds as a GPL auxiliary client importing `SND_SOC_SOF_CLIENT`. Runtime validation is writing counts/durations, observing result strings, PM get/put balance, and firmware remaining responsive after stress.
