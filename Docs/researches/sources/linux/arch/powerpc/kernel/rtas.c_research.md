# Research: sources/linux/arch/powerpc/kernel/rtas.c

## Purpose
This is the core PowerPC RTAS implementation. It discovers firmware RTAS services from the device tree, serializes firmware calls, exposes the privileged `sys_rtas` syscall, and provides common kernel wrappers for power, sensor, indicator, suspend, panic, and timebase operations.

## Important APIs/Data Structures
- `struct rtas_function` and `struct rtas_filter`: describe known RTAS services, their tokens, syscall exposure policy, and any per-function mutex requirements.
- `rtas_function_token()`, `rtas_call()`, `rtas_call_unlocked()`: the main public lookup and call entry points used by the rest of the architecture code and some drivers.
- `rtas_token_to_function_xarray`: reverse map from token to descriptor for tracing and syscall validation.
- Global `rtas_args` plus `rtas_lock`: shared call buffer and serialization primitive for almost all RTAS invocations.
- `rtas_busy_delay()` / `rtas_error_rc()`: standard retry and Linux errno translation helpers for firmware return codes.
- `rtas_flash_term_hook`: optional reboot/poweroff hook used by `rtas_flash.c`.

## Control Flow
- Early discovery starts in `early_init_dt_scan_rtas()` and `rtas_initialize()`, which locate `/rtas`, populate `rtas.base/entry/size`, initialize log sizing, fill the function table from DT properties, and allocate the user RMO buffer for syscall-mediated RTAS buffers.
- Runtime callers usually resolve a token with `rtas_function_token()` and then call `rtas_call()`. That path validates runtime state, takes `rtas_lock`, marshals arguments into the big-endian firmware buffer, enters firmware through `do_enter_rtas()`, and logs last-error buffers on `-1` returns.
- `do_enter_rtas()` decides whether tracing is safe, then reaches the assembly trampoline in `rtas_entry.S`.
- The `sys_rtas` path copies user arguments, validates counts, resolves the token through the reverse map, blocks unapproved services or out-of-RMO buffers via `block_rtas_call()`, special-cases `ibm,suspend-me`, and otherwise runs the same serialized firmware entry path.
- Higher-level helpers such as `rtas_restart()`, `rtas_power_off()`, `rtas_ibm_suspend_me()`, `rtas_os_term()`, `rtas_activate_firmware()`, `rtas_give_timebase()`, and `rtas_take_timebase()` are thin policy wrappers over the common call path.

## Dependencies
- Device-tree and memblock code for RTAS node discovery and low-address buffer allocation.
- `rtas_entry.S` for the actual real-mode firmware transition.
- Security lockdown hooks for restricting RTAS error-injection services.
- Error-log handling via `log_error()` and RTAS last-error retrieval.
- Tracing, lockdep, and xarray infrastructure for observability and token lookup.

## Integration Points
- `setup-common.c` calls `rtas_initialize()` during architecture setup.
- `rtasd.c`, `rtas_flash.c`, and `rtas_pci.c` all consume the token lookup and call helpers from this file.
- Machine restart, halt, and power-off paths route through the RTAS helpers when the platform uses RTAS-backed power control.
- User space reaches a restricted subset of RTAS through `SYSCALL_DEFINE1(rtas)`.

## Risks
- RTAS is globally serialized for correctness, so long-running or busy-looping firmware calls can stall other RTAS users.
- Many interfaces require buffers below 4 GB and inside the reserved RMO window; validation mistakes here are security-sensitive.
- Real-mode and offline-CPU contexts disable tracing and have tighter safety constraints.
- The file mixes early boot, panic, reboot, syscall, and firmware policy logic, so call-order assumptions are easy to break.

## Test/Build Signals
- `arch_initcall(rtas_token_to_function_xarray_init)` builds the reverse map after early initialization.
- `SYSCALL_DEFINE1(rtas)` is the explicit user ABI surface.
- Numerous helpers are exported with `EXPORT_SYMBOL_GPL`, indicating cross-file linkage is expected.
- Build behavior is heavily gated by `CONFIG_PPC64`, endianness, and firmware feature detection rather than standalone unit tests.
