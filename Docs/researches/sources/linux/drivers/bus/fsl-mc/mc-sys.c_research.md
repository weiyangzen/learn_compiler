# Research: sources/linux/drivers/bus/fsl-mc/mc-sys.c

## Purpose
Implements the low-level MC command transport over a mapped portal. It serializes access to a portal, writes command descriptors, polls for completion in sleepable or atomic contexts, and converts firmware status codes into Linux errors.

## Important APIs/data structures
- `mc_send_command()`: exported transport primitive used by nearly every higher-level MC command wrapper.
- `mc_cmd_hdr_read_cmdid()`: exported helper for decoding command IDs from a command header.
- `mc_write_command()` / `mc_read_response()`: portal MMIO helpers for request/response transfer.
- `mc_polling_wait_preemptible()` / `mc_polling_wait_atomic()`: completion wait loops for mutex-backed vs spinlock-backed portals.
- `mc_status_to_error()` / `mc_status_to_string()`: translate `enum mc_cmd_status` values into Linux errno/log strings.

## Control flow
- `mc_send_command()` first rejects hardirq callers when the portal was not created for atomic use.
- It locks the portal with either `mutex_lock()` or `raw_spin_lock_irqsave()`.
- It writes all command parameters, then commits the command by writing the header last.
- Completion is polled:
  - sleepable portals use `usleep_range()`
  - atomic portals use `udelay()`
- On timeout it logs debug information including portal address, token, and command ID.
- On firmware completion with non-OK status it logs the decoded status and maps it to a Linux errno.
- It always unlocks before returning.

## Dependencies
- `struct fsl_mc_io` from the public/private MC headers.
- MMIO accessors `writeq`, `readq_relaxed`, and endian conversions.
- Timing helpers `usleep_range()`, `udelay()`, and jiffies arithmetic.

## Integration points
- All higher-level command wrappers in `obj-api.c`, DPRC/DPMCP helpers, bus probing, UAPI command dispatch, and portal setup depend on this file.
- The locking contract here must match the context flag selected in `mc-io.c`.

## Risks
- This transport is fully polling-based; long-running firmware operations tie up the caller and can amplify latency under contention.
- Wrong portal-context flags cause `-EINVAL` in hardirq context or unsafe sleeping if misused elsewhere.
- Status-to-error mapping is table-driven and incomplete values fall back to `-EINVAL`, which can hide newer firmware semantics.
- The code assumes little-endian on-wire layout with explicit conversions around MMIO helpers; layout mistakes elsewhere would surface here as opaque command failures.

## Test/build signals
- `mc_send_command()` is `EXPORT_SYMBOL_GPL()`, so many build units depend on it.
- Runtime validation appears as successful command completion with no debug errors, or explicit debug logs on timeout/status failures.
- There are no local tests; transport correctness is inferred from all higher-level MC operations functioning.
