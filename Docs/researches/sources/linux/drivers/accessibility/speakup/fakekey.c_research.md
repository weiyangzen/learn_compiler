# Research: sources/linux/drivers/accessibility/speakup/fakekey.c

## Purpose
This file implements Speakup's virtual keyboard support for synthesizing a Down-arrow keystroke into the input subsystem. It allows Speakup to emulate specific key actions while marking them so its own event handling can recognize synthetic origin.

## Important APIs/Data Structures
- Per-CPU flag `reporting_keystroke` tracks whether the current CPU is processing a Speakup-generated key event.
- `virt_keyboard` stores the registered virtual `input_dev`.
- Public APIs:
  - `speakup_add_virtual_keyboard()`
  - `speakup_remove_virtual_keyboard()`
  - `speakup_fake_down_arrow()`
  - `speakup_fake_key_pressed()`
- Input subsystem primitives: `input_allocate_device`, `input_register_device`, `input_report_key`, `input_sync`.

## Control Flow
- Setup code calls `speakup_add_virtual_keyboard()`, which allocates an input device, declares `EV_KEY` and `KEY_DOWN` capability bits, and registers it.
- When Speakup wants to simulate navigation, `speakup_fake_down_arrow()` disables local IRQs, disables preemption, marks the current CPU as reporting a fake keystroke, emits press and release for `KEY_DOWN`, syncs the input device, then restores CPU state.
- Consumers can call `speakup_fake_key_pressed()` to detect whether the current CPU is inside a simulated key-reporting window.
- Teardown runs through `speakup_remove_virtual_keyboard()`, unregistering the device if it exists.

## Dependencies
- Linux input core and keycode definitions.
- Per-CPU infrastructure and CPU-local execution guarantees from `local_irq_save()` and `preempt_disable()`.
- Speakup core only via the public function declarations in `speakup.h`; this file is otherwise self-contained.

## Integration Points
- Acts as an adapter between Speakup command logic and generic input consumers that respond to arrow-key navigation.
- The per-CPU `reporting_keystroke` flag is the integration hook that lets higher-level Speakup event paths distinguish synthetic events from user input.
- Included in `speakup-y`, so virtual-key support is part of the standard core rather than a backend-specific add-on.

## Risks
- The virtual device advertises only `KEY_DOWN`, so the implementation is intentionally narrow and would need extension for broader fake-key behavior.
- IRQ and preemption suppression make the synthetic event emission atomic with respect to CPU migration, but they also mean this path should stay very short; any growth here would raise latency concerns.
- If setup fails and callers do not guard against `virt_keyboard == NULL`, later fake-key emission would be unsafe; correct integration must respect the setup result.

## Test/Build Signals
- Successful runtime registration yields an input device named `Speakup` with bus type `BUS_VIRTUAL`.
- The file is always part of the core Speakup composite object when `CONFIG_SPEAKUP` is enabled.
- Error propagation from `input_register_device()` provides a clean build/runtime signal for environments lacking input subsystem support.
