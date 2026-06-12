# Research: sources/linux/drivers/gpu/drm/xe/xe_guard.h

## Purpose

This header implements a small spinlock-protected guard for mutually incompatible feature modes. It is not a data lock; it is a lightweight state gate that lets a feature be armed either for shared lockdown or single exclusive use.

## Important APIs/Data Structures

- `struct xe_guard` stores `counter`, `name`, last `owner`, and a spinlock.
- `xe_guard_init()` initializes the spinlock, resets the counter to idle, and stores the debug name.
- `xe_guard_arm()` attempts to enter lockdown mode or exclusive mode.
- `xe_guard_disarm()` releases a matching lockdown or exclusive arm.
- `xe_guard_mode_str()` converts the mode flag to `"lockdown"` or `"exclusive"`.

The counter encodes state: `0` means idle, negative means exclusive active, and positive means lockdown active. Multiple lockdown users may coexist, but only one exclusive user is allowed.

## Control Flow

`xe_guard_arm()` takes the spinlock with the cleanup-style `guard(spinlock)` helper. In lockdown mode, it rejects the request with `-EBUSY` if exclusive mode is active, otherwise increments `counter`. In exclusive mode, it rejects active lockdown with `-EPERM`, rejects an existing exclusive owner with `-EUSERS`, otherwise decrements `counter` to `-1`. On success it updates `owner`.

`xe_guard_disarm()` also takes the spinlock. A lockdown disarm must see a positive counter and decrements it. An exclusive disarm must see exactly `-1` and increments back to idle. Mismatched disarms return `false` and do not modify state.

## Dependencies

The header depends on Linux spinlocks and cleanup guard support. It also uses standard errno values and boolean types available from the kernel include context.

## Integration Points

Callers can embed `struct xe_guard` in subsystem state to prevent activation of a feature while another incompatible mode is locked down. The optional `owner` pointer and `name` string support diagnostics, but this header does not print or enforce owner identity.

## Risks

This guard does not protect arbitrary data and must not be substituted for an `rw_semaphore` or regular lock around shared memory. The API trusts callers to pass the same mode to disarm that they used to arm. `owner` is overwritten by the last successful arm and is not a refcounted object. Return codes differ by failure reason, so callers should not collapse them if they need useful diagnostics.

## Test/Build Signals

Build coverage comes from compiling users of the inline API. Functional checks should exercise idle-to-lockdown, multiple lockdown arms, lockdown rejection during exclusive, exclusive rejection during lockdown, exclusive double-arm rejection, and mismatched disarm failure. There are no in-file Kunit hooks.
