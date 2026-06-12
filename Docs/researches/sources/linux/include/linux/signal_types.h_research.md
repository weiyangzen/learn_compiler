# Research: sources/linux/include/linux/signal_types.h

## Purpose
`signal_types.h` defines the core in-kernel signal data structures that back signal queuing, pending signal sets, sigaction state, and the currently delivered signal. It separates data layouts from the helper logic in `signal.h`.

## Important APIs/data structures
- `kernel_siginfo_t` wraps `__SIGINFO` for in-kernel siginfo storage.
- `struct sigqueue` stores a queued realtime signal list node, flags, `kernel_siginfo_t`, and associated user counts.
- `struct sigpending` combines a queued-signal list with a `sigset_t` bitmap.
- `struct sigaction` stores handler, flags, optional restorer, and signal mask, with architecture-specific field ordering for IRIX-style sigaction.
- `struct k_sigaction` wraps `struct sigaction` and may include an architecture-specific kernel restorer.
- `struct old_sigaction` is available under `CONFIG_OLD_SIGACTION`.
- `struct ksignal` packages a selected action, siginfo, and signal number for delivery.
- `SA_IMMUTABLE` is an internal flag used to prevent races between sigaction and forced signals; `UAPI_SA_FLAGS` enumerates user-visible action flags.

## Control flow
Signal generation allocates or fills `sigqueue` entries and records bits in `sigpending`. Signal action installation updates `k_sigaction` state. Delivery selects a `ksignal`, which carries both the action and siginfo to architecture-specific frame setup. Old sigaction compatibility is compiled only when configured.

## Dependencies
The header includes kernel types and UAPI signal definitions. Architecture macros such as `__ARCH_HAS_IRIX_SIGACTION`, `__ARCH_HAS_SA_RESTORER`, `__ARCH_HAS_KA_RESTORER`, `SA_RESTORER`, and `__ARCH_UAPI_SA_FLAGS` alter structure layout and exported flag masks.

## Integration points
These structures are consumed by the signal core, task signal state, architecture signal delivery code, user ABI conversion paths, and resource accounting through `struct ucounts`.

## Risks
Structure layout is ABI-sensitive where UAPI fields are involved and architecture-specific restorer fields are present. `sa_mask` is intentionally last for extensibility. `UAPI_SA_FLAGS` must not expose internal-only flags such as `SA_IMMUTABLE`.

## Test/build signals
Build signals include architecture variations for sigaction layout/restorer support and `CONFIG_OLD_SIGACTION`. Runtime validation should cover sigaction installation, realtime signal queuing/accounting, pending set behavior, forced-signal races involving immutable actions, and compatibility old-sigaction paths where enabled.
