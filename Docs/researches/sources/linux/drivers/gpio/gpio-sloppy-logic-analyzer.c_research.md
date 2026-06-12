# Research: sources/linux/drivers/gpio/gpio-sloppy-logic-analyzer.c

## Purpose
`gpio-sloppy-logic-analyzer.c` is a debug-oriented GPIO polling logic analyzer. It claims a named GPIO array, samples it at a requested delay, and exposes metadata, controls, and captured sample data through debugfs.

## Important APIs/data structures
`struct gpio_la_poll_priv` stores a mutex for the sample blob, current buffer index, GPIO descriptor array, requested delay, measured acquisition delay, debugfs blob wrappers, debugfs dentries, device pointer, and trigger byte sequence. Constants cap probes at 8 so each sample fits in one byte.

## Control flow
Late init creates a top-level debugfs directory and registers the platform driver early enough to claim GPIOs before later pinmuxing. Probe allocates state, initializes the default buffer, gets the `probe` GPIO array as inputs, enforces non-sleeping descriptors and at most 8 probes, reads `probe-names`, assigns consumer names, builds metadata, and creates debugfs controls. Writing `capture` disables local IRQs and preemption, measures GPIO-array acquisition time, rejects impossible sample delays, waits for optional trigger states, fills the sample buffer with GPIO states using `ndelay()`, then recreates the read-only `sample_data` blob. Writing `trigger` stores pairs of mask/value bytes used before capture.

## Dependencies
The file depends on platform/OF matching, GPIO consumer arrays, debugfs, vmalloc, timekeeping, preemption/IRQ control, and non-sleeping GPIO providers.

## Integration points
The OF compatible is `gpio-sloppy-logic-analyzer`. Userspace is expected to drive it through debugfs entries under `gpio-sloppy-logic-analyzer/<device>`, with `meta_data`, `delay_ns`, `delay_ns_acquisition`, `buf_size`, `capture`, `trigger`, and generated `sample_data`.

## Risks
The analyzer is explicitly non-deterministic and blocks local interrupts/preemption during capture, so it can disturb the system. It rejects GPIOs that can sleep; this limits usable providers. Trigger writes replace previous trigger data without a dedicated lock, so expected usage should configure triggers outside capture. Buffer size is user-controlled and can become large, though allocation failure is handled. Delay lower than measured acquisition time returns `-ERANGE`.

## Test/build signals
Build coverage requires debugfs and GPIO consumer APIs. Runtime tests should verify probe-name count validation, rejection of more than 8 probes and sleeping GPIOs, debugfs file creation/removal, buffer resizing, capture failure before delay is set, acquisition-delay reporting, trigger matching, sample_data creation, and interruptible capture behavior when a fatal signal is pending.
