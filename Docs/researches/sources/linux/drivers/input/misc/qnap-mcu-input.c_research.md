# Research: sources/linux/drivers/input/misc/qnap-mcu-input.c

## Purpose
Input companion driver for QNAP MCU devices. It polls the MCU for power-key state and sends MCU commands for beeper requests.

## Important APIs/Data Structures
`struct qnap_mcu_input_dev` binds an input device, `struct qnap_mcu`, parent device, beeper work, and pending beep type. The driver uses `qnap_mcu_exec()` for polling and `qnap_mcu_exec_with_ack()` for beeps. Input capabilities are `KEY_POWER`, `SND_BELL`, and `SND_TONE`.

## Control Flow
Probe gets the MCU from the parent, allocates input, configures event/close callbacks, sets up polling at 500 ms, and registers the device. Poll sends `@CV`, verifies that the reply echoes the command, converts `reply[3] - 0x30` into a key state, and reports `KEY_POWER`. Sound events reject unsupported codes/negative values, ignore zero, store bell/tone type, and schedule work. Beeper work sends `@C2` for bell or `@C3` for tone.

## Dependencies
Depends on the QNAP MCU MFD interface, platform child creation, input polling helpers, and workqueue support.

## Integration Points
The parent MCU driver provides command transport. Userspace observes power key events and can request simple MCU-timed beeps via input sound events.

## Risks
Malformed replies only log and skip reporting. `beep_type` is shared with scheduled work without locking; overlapping sound events may coalesce to the last type. Beep duration is controlled by firmware, so zero-value stop requests cannot cancel a beep.

## Test/Build Signals
Build requires `linux/mfd/qnap-mcu.h`. Runtime signals are correct `@CV` reply parsing, evdev `KEY_POWER` events, `SND_BELL` and `SND_TONE` command transmission, and no pending work after input close.
