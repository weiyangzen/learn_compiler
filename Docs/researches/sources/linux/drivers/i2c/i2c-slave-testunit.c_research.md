# Research: sources/linux/drivers/i2c/i2c-slave-testunit.c

## Purpose

This driver implements an I2C slave-mode test unit. A master writes command registers to the slave, and the driver later performs test actions such as master reads, SMBus host notify, SMBus alert behavior, block process-call responses, and kernel-version reporting.

## Important APIs/Data Structures

- `enum testunit_cmds` defines supported command codes: read bytes, SMBus host notify, SMBus block process call, version read with repeated start, and SMBus alert request.
- `enum testunit_regs` defines command, low data, high data, and delay registers.
- `struct testunit_data` stores flags, register bytes, indices, client pointer, delayed work, optional alert GPIO, and completion.
- `i2c_slave_testunit_slave_cb` handles the main slave register protocol.
- `i2c_slave_testunit_work` executes delayed command actions in process context.
- `i2c_slave_testunit_smbalert_cb` temporarily handles Alert Response Address behavior.

## Control Flow

- Probe allocates state, initializes completion and delayed work, obtains an optional non-sleeping GPIO, truncates version text if needed, and registers the main slave callback.
- The main callback receives up to four command-register bytes; on STOP after a complete command it sets an in-process flag and queues delayed work based on the delay register.
- Reads report command progress, process-call data, or NUL-terminated kernel release version depending on the command and write state.
- The worker executes read-byte tests through `i2c_transfer`, sends SMBus host notify to address `0x08`, or temporarily re-registers the client at `0x0c` to emulate SMBus alert response.
- Remove cancels delayed work and unregisters the slave client.

## Dependencies

- I2C slave registration, I2C master transfers, workqueues, completions, GPIO descriptors, and generated `UTS_RELEASE`.
- Optional SMBus host-notify and alert infrastructure are exercised through standard I2C addresses and callbacks.
- GPIO used for SMBALERT must be usable without sleeping.

## Integration Points

- Used by I2C adapter and protocol tests that need a programmable slave endpoint.
- Interacts with `i2c-smbus.c` alert and host-notify paths by generating their expected bus traffic.
- Depends on adapter support for slave mode and, for worker actions, for the relevant master transfer behavior.

## Risks

- The callback NACKs while a command is in process or after an error until STOP, so tests must observe the protocol state machine.
- The SMBus alert command temporarily unregisters and re-registers the same client at a different address; failure paths must restore the original address.
- Optional alert GPIO cannot sleep, limiting supported GPIO providers.
- `test_bit(TU_FLAG_IN_PROCESS | TU_FLAG_NACK, ...)` treats combined bit constants as a bit number, which is a subtle expression to audit if behavior changes.

## Test/Build Signals

- Build signal: requires I2C slave support, workqueues, GPIO descriptors, completions, and generated release headers.
- Runtime signal: command writes followed by STOP schedule work and readbacks show command progress or version text.
- Alert signal: SMBALERT request toggles GPIO and completes when the alert response is read.
- Negative signal: unsupported GPIO sleeping behavior returns `-EDEADLK`; adapters without slave support fail probe.
