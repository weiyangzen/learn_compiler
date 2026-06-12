# Research: sources/linux/drivers/media/cec/core/cec-pin.c

## Purpose
This file implements a bit-banged CEC adapter over generic pin operations. It provides CEC transmit, receive, monitor-pin, debug status, and optional error-injection behavior using an hrtimer-driven state machine and a helper kthread.

## Important APIs/Data Structures
Public symbols are `cec_pin_changed` and `cec_pin_allocate_adapter`. Internal pieces include the CEC timing constants, `states[]` table, `cec_pin_update`, `cec_pin_timer`, `cec_pin_thread_func`, adapter ops in `cec_pin_adap_ops`, and the transmit/receive state handlers `cec_pin_tx_states()` and `cec_pin_rx_states()`. State lives in `struct cec_pin` from `cec-pin-priv.h`.

## Control Flow
`cec_pin_allocate_adapter()` creates a normal CEC adapter with monitor capabilities and attaches pin state. Enabling the adapter starts the pin kthread and hrtimer. The hrtimer samples or drives the CEC line, detects start bits, clocks receive data, schedules ACK pulses, waits for signal-free time, and drives transmit bits. The kthread forwards completed received messages to `cec_received_msg_ts()`, transmit results to `cec_transmit_attempt_done_ts()`, pin-level edge events to monitor file handles, and IRQ enable/disable requests to pin ops.

## Dependencies
The file depends on hrtimers, kthreads, waitqueues, `udelay`, seq_file status output, CEC core adapter APIs, and driver-provided `struct cec_pin_ops` callbacks for reading/driving the CEC line and optionally HPD/5V/IRQ support.

## Integration Points
`cec-gpio.c` is a direct platform user of this software-pin layer. The CEC core sees it as a normal `struct cec_adapter` through `cec_pin_adap_ops`. Error-injection hooks integrate with `cec-pin-error-inj.c` when configured, and monitor-pin events are delivered through `cec-adap.c`.

## Risks
CEC timing margins are narrow, so hrtimer latency and preemption affect correctness; the code tracks overruns in status output. The timer, kthread, IRQ callback, and adapter lock interact, making shutdown and IRQ-mode transitions sensitive. Software arbitration, ACK, low-drive detection, and monitor modes are protocol-heavy and can regress subtly. Error-injection paths intentionally create invalid bus behavior and must not leak into normal operation.

## Test/Build Signals
Signals include successful `CEC_GPIO` builds, adapter enable/disable without stuck timers or kthreads, CEC transmit/receive on a GPIO line, monitor-pin edge events, debugfs status counters, and error-injection behavior when `CEC_PIN_ERROR_INJ` is enabled.
