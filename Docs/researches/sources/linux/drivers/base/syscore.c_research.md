# Research: sources/linux/drivers/base/syscore.c

## Purpose

`syscore.c` manages the list of system-core callbacks that must run around suspend, resume, and shutdown when most of the normal driver model is no longer appropriate. It is a small coordination layer for low-level platform and core subsystems.

## Important APIs/Data Structures

- `syscore_list` is the global list of registered `struct syscore` objects.
- `syscore_lock` serializes registration, unregistration, and shutdown traversal.
- Exported APIs are `register_syscore()`, `unregister_syscore()`, `syscore_suspend()`, `syscore_resume()`, and `syscore_shutdown()`.
- Each `struct syscore` supplies an `ops` table with optional `suspend`, `resume`, and `shutdown` callbacks plus a `data` pointer.

## Control Flow

- Registration appends a `syscore` descriptor to `syscore_list`; unregistration removes it.
- `syscore_suspend()` is compiled under `CONFIG_PM_SLEEP`. It traces entry, rejects suspend if wakeup interrupts are already pending, warns if interrupts are not disabled, then walks the list in reverse order and invokes each `suspend` callback.
- If a suspend callback fails, the function logs the failure and resumes every later entry it already suspended by walking forward from the failure point with `list_for_each_entry_continue()`.
- `syscore_resume()` traces entry and walks the list in forward order, invoking each `resume` callback and asserting that interrupts remain disabled.
- `syscore_shutdown()` takes the mutex and invokes `shutdown` callbacks in reverse order, mirroring teardown semantics.

## Dependencies

- Uses `struct syscore` and callback types from `<linux/syscore_ops.h>`.
- Uses suspend/power infrastructure via `<linux/suspend.h>` and the power tracepoint `trace_suspend_resume()`.
- Uses kernel list and mutex primitives.

## Integration Points

- Low-level platform code and core subsystems register callbacks here when they must run after normal device suspend ordering has finished.
- Power-management tracing sees `syscore_suspend` and `syscore_resume` as explicit trace events.
- Shutdown ordering integrates with generic initcall-debug logging through `initcall_debug`.

## Risks

- Callbacks are expected to run with one CPU online and interrupts disabled; a callback that sleeps or reenables interrupts breaks the model and is only caught by warnings.
- Ordering is significant: suspend/shutdown run in reverse registration order, resume runs forward. Incorrect registration order can produce hard-to-debug platform failures.
- Error recovery on suspend only resumes the subset already traversed; callback authors must tolerate partial suspend state.

## Test/Build Signals

- Build-time coverage is straightforward: exported symbols and conditional `CONFIG_PM_SLEEP` compilation.
- Runtime signals are the suspend/resume tracepoints and warning messages about interrupt state.
- No dedicated tests are listed for this file; validation is through suspend/resume/shutdown behavior on platforms that register syscore handlers.
