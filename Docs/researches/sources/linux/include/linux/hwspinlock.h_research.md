# Research: sources/linux/include/linux/hwspinlock.h

## Purpose
This header exposes the hardware spinlock framework API for synchronizing with remote processors or hardware agents through lock registers. It includes registration APIs for hardware lock banks, request/free helpers, device-tree lookup helpers, managed resource variants, and inline lock/unlock wrappers for several calling contexts.

## Important APIs/Data Structures
Mode flags are `HWLOCK_IRQSTATE`, `HWLOCK_IRQ`, `HWLOCK_RAW`, and `HWLOCK_IN_ATOMIC`. Framework functions include `hwspin_lock_register()`, `hwspin_lock_unregister()`, `hwspin_lock_request_specific()`, `hwspin_lock_free()`, `of_hwspin_lock_get_id()`, `of_hwspin_lock_get_id_byname()`, `hwspin_lock_bust()`, and devm variants. Inline lock APIs include trylock, timeout lock, and unlock variants for normal, irqsave, irq, raw, and atomic contexts.

## Control Flow
Providers register a bank of hardware locks. Consumers request a specific lock, then acquire it through a wrapper that selects the appropriate low-level mode. Trylock calls return immediately; timeout calls busy-loop without sleeping until the lock is acquired or the timeout expires. Unlock calls must match the acquisition mode to restore preemption and interrupt state correctly. Disabled builds make most consumer calls no-op or return `ERR_PTR(-ENODEV)` while provider registration is intentionally unavailable.

## Dependencies
The header depends on `linux/err.h`, `linux/sched.h`, device and device-tree types, and `CONFIG_HWSPINLOCK`.

## Integration Points
It integrates with remoteproc, inter-processor communication drivers, SoC mailbox/shared-memory hardware, device-tree lock IDs, and devres-managed driver probe/remove lifecycles.

## Risks
Hardware locks should be held for very short periods because remote agents may spin on interconnect-visible registers. The raw mode requires caller-side protection to avoid deadlock around sleepable operations. Timeout lock functions never sleep, so long timeouts in atomic paths are dangerous. Unlocking with the wrong mode can leave interrupts or preemption in the wrong state.

## Test/Build Signals
Build with `CONFIG_HWSPINLOCK` enabled and disabled. Runtime signals include provider bank registration, DT lookup by index and name, request/free lifecycle, busy lock timeout behavior, interrupt/preemption state restoration, and bust support where hardware implements it.
