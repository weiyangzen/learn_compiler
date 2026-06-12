# Research: sources/linux/drivers/input/keyboard/gpio_keys.c

## Purpose
This is the interrupt-driven GPIO keys/buttons driver. It converts DT or platform-data button descriptions into input events for GPIO-backed or IRQ-only buttons, supports debounce, wakeup, sysfs enable/disable controls, and suspend/resume state management.

## Important APIs/Data Structures
- `struct gpio_button_data`: per-button state including button descriptor, input device, GPIO descriptor, mutable keycode pointer, IRQ/wakeirq, release/debounce timers, delayed work, debounce settings, and suspend/disabled/key-pressed flags.
- `struct gpio_keys_drvdata`: platform data, input device, disable mutex, keymap, and flexible per-button state array.
- Sysfs attributes `keys`, `switches`, `disabled_keys`, and `disabled_switches` expose disable-capable EV_KEY/EV_SW buttons.
- `struct gpio_keys_platform_data` and `struct gpio_keys_button` from `<linux/gpio_keys.h>` are the core board description format.

## Control Flow
Probe obtains platform data or builds it from child firmware nodes, allocates driver state/keymap/input device, sets input identity and callbacks, then calls `gpio_keys_setup_key()` for each button. That setup function requests GPIOs or IRQ-only lines, configures debounce, selects the correct ISR, requests main IRQ and optional wake IRQ, installs cleanup actions, and records wakeup capability. Probe then registers the input device and initializes device wakeup.

GPIO-backed interrupts run `gpio_keys_gpio_isr()`, which handles wake bookkeeping and schedules either an hrtimer or delayed work to read the GPIO after debounce. IRQ-only buttons run `gpio_keys_irq_isr()`, synthesize key press immediately, and use a release timer when needed. Open reports current GPIO state; suspend either enables IRQ wake sources or closes the input path; resume disables wake sources, reopens if needed, and reports current state.

## Dependencies
- Platform/OF compatible `gpio-keys`, GPIO descriptor and legacy GPIO APIs, IRQ subsystem, hrtimers, workqueues, input core, PM wakeup APIs, and DT input bindings.
- Firmware properties include `linux,code`, `linux,input-type`, `linux,input-value`, `wakeup-source`, `gpio-key,wakeup`, `wakeup-event-action`, `linux,can-disable`, and `debounce-interval`.

## Integration Points
- Registers platform driver `gpio-keys` at late init.
- Creates a host-bus input device named from platform data or `pdev->name`.
- Exposes sysfs controls through driver `dev_groups`.
- Supports separate main IRQ and wake IRQ routing for platforms with deep idle/suspend constraints.

## Risks
- There are two button models, GPIO-backed and IRQ-only, with different release semantics; wrong firmware description can cause stuck or synthetic releases.
- Sysfs disabling is allowed only for non-shared IRQs marked `can_disable`; bitmap validation must match current input capabilities.
- Wake trigger reconfiguration depends on active-low and `wakeup-event-action`, so incorrect polarity can break wake behavior.
- Debounce path uses hrtimer only for non-sleeping GPIOs and workqueue otherwise, producing different latency profiles.

## Test/Build Signals
- Build requires GPIO, input, platform, IRQ, hrtimer/workqueue, OF, and PM support.
- Runtime testing should cover GPIO buttons, IRQ-only buttons, debounce, EV_KEY/EV_SW/EV_ABS reporting, sysfs disable/enable, wakeup-source suspend/resume, and initial state reporting on open/resume.
