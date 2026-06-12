# Research: sources/linux/drivers/bus/ts-nbus.c

## Purpose
This driver implements Technologic Systems NBUS as a GPIO-bitbanged internal board bus used on TS-4600-class systems to communicate with FPGA-backed peripherals. It owns the GPIO protocol, enables the FPGA via PWM, and populates child devices that use the bus.

## Important APIs/Data Structures
- `struct ts_nbus`: holds the PWM gate, eight data GPIOs, handshake/control GPIOs (`csn`, `txrx`, `strobe`, `ale`, `rdy`), and a mutex.
- Exported APIs: `ts_nbus_read()` and `ts_nbus_write()` provide 16-bit register access for child drivers.
- Bus helpers: `ts_nbus_set_direction()`, `ts_nbus_reset_bus()`, `ts_nbus_start_transaction()`, `ts_nbus_read_bus()`, and `ts_nbus_write_bus()`.
- Lifecycle hooks: `ts_nbus_probe()` and `ts_nbus_remove()`.

## Control Flow
- Probe allocates `struct ts_nbus`, acquires all required GPIO descriptors, requests/configures the PWM, enables it at 100% duty cycle, stores the bus object as driver data, and populates child platform devices from DT.
- Read transactions lock the bus, set `txrx` to read mode, write the target address, flip the data lines to input, then read two bytes MSB-first until the FPGA deasserts `rdy`.
- Write transactions lock the bus, set `txrx` to write mode, write the address, emit two data bytes MSB-first, and then pulse `csn` until `rdy` signals completion.
- Remove shuts the FPGA down by disabling PWM under the same bus mutex.

## Dependencies
- GPIO consumer API for all bus lines.
- PWM framework for the FPGA clock/enable signal.
- OF platform population for child nodes.
- External consumers include any child driver that receives a `struct ts_nbus *` from parent driver data and calls the exported read/write helpers.

## Integration Points
- DT bindings are central: the driver expects `ts,data`, `ts,csn`, `ts,txrx`, `ts,strobe`, `ts,ale`, and `ts,rdy` GPIOs plus a PWM resource.
- Child devices are instantiated below the NBUS node by `of_platform_populate()`.
- The exported symbols make this file the transport layer for other TS FPGA peripheral drivers.

## Risks
- The handshake loops around `rdy` have no explicit timeout, so broken hardware or wiring can stall callers indefinitely.
- GPIO direction flips are part of the protocol; any mismatch between electrical design and descriptor polarity will corrupt transfers.
- All accesses are serialized under one mutex, so a slow or wedged transaction blocks every NBUS client.

## Test/Build Signals
- Build signal: platform driver registration via `module_platform_driver(ts_nbus_driver)` and availability of exported GPL symbols.
- Probe signal: the driver logs `initialized` only after GPIO acquisition, PWM programming, and child population succeed.
- Runtime signal: child drivers should be able to read/write 16-bit FPGA registers consistently.
- Failure signals are mostly `dev_err_probe()` messages for missing GPIOs/PWM or stalled transactions observed by callers.
