# Research: sources/linux/drivers/gnss/sirf.c

## Purpose
- Implements SiRFstar serial GNSS receiver support with custom power, wakeup, and serdev management.
- Handles receivers that use regulators plus optional on/off and wakeup GPIOs rather than the generic serial helper.

## Important APIs/Data Structures
- `struct sirf_data` stores GNSS/serdev devices, speed, `vcc` and `lna` regulators, optional `on_off` and `wakeup` GPIOs, IRQ, active/open state, serdev refcount, mutexes, and wait queue.
- `sirf_gnss_ops` implements GNSS core open, close, and raw write.
- `sirf_serdev_ops` receives UART bytes and forwards them to `gnss_insert_raw()` only while the GNSS device is open.
- Power helpers include `sirf_set_active()`, `sirf_wait_for_power_state()`, runtime suspend/resume, and wakeup IRQ handling.

## Control Flow
- Probe allocates `sirf_data` and a GNSS core device, configures serdev callbacks, parses baud rate, acquires regulators/GPIOs, optionally requests wakeup IRQ, forces hibernate when needed, enables PM, and registers the GNSS device.
- Open marks the GNSS path open, opens the serdev with reference counting, and runtime-resumes the hardware.
- Receive callbacks can infer active state from incoming data when no wakeup GPIO exists, then push data to the GNSS FIFO.
- Runtime suspend pulses on/off or disables `vcc`, then disables `lna`; resume enables `lna`, then wakes or powers `vcc`.
- Remove deregisters the GNSS device, disables PM or powers down, frees IRQ, disables retained power, and drops the GNSS device.

## Dependencies
- Depends on serdev, regulator framework, GPIO descriptors, IRQs, runtime/system PM, OF matching, and GNSS core.
- Binds to several SiRF-compatible OF strings including `fastrax,uc430`, `linx,r4`, and `wi2wi,*`.

## Integration Points
- Registers directly with the GNSS core instead of using `gnss_serial`.
- Integrates wakeup GPIO state and report-cycle heuristics with runtime PM.

## Risks
- Without a wakeup GPIO, active/off detection depends on data arriving within `SIRF_REPORT_CYCLE`, which can be unreliable with long report intervals or power-saving modes.
- On/off pulse retry logic can still leave hardware state unknown after repeated timeouts.
- Serdev open reference counting must remain balanced across GNSS open paths and power-state probing.

## Test/Build Signals
- Build success checks GPIO/regulator/PM/GNSS APIs.
- Runtime signals include correct `/dev/gnssN` type SiRF, successful wake/hibernate transitions, wakeup IRQ state changes, incoming data after open, and clean suspend/resume with IRQ disable/enable.
