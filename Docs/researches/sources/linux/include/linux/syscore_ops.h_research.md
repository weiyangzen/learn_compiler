# Research: sources/linux/include/linux/syscore_ops.h

## Purpose
This header defines registration for system core operations that run during suspend, resume, and shutdown for core kernel components.

## Important APIs/Data Structures
Core structures are `struct syscore_ops`, with `suspend`, `resume`, and `shutdown` callbacks, and `struct syscore`, which stores a list node, callback table, and opaque data pointer. APIs include `register_syscore()`, `unregister_syscore()`, `syscore_suspend()`, `syscore_resume()`, and `syscore_shutdown()`.

## Control Flow
Subsystems register a `struct syscore`. During system sleep, PM core calls `syscore_suspend()` and later `syscore_resume()` when `CONFIG_PM_SLEEP` is enabled. Shutdown paths call `syscore_shutdown()`. Callback implementations receive the registered data pointer.

## Dependencies
The header depends on `linux/list.h` and conditionally exposes suspend/resume declarations under `CONFIG_PM_SLEEP`.

## Integration Points
It integrates low-level kernel subsystems with PM and shutdown sequencing, especially components that are too fundamental for ordinary device PM ordering.

## Risks
Syscore callbacks run in sensitive global transition paths, so failures or sleeping in inappropriate context can break suspend/resume or shutdown. Registration lifetime must outlive callback invocation and be unregistered before freeing the containing object.

## Test/Build Signals
Build signals include PM sleep enabled and disabled configurations. Runtime signals include ordered syscore callback invocation during suspend/resume, clean shutdown callback execution, and no use-after-free after unregister.
