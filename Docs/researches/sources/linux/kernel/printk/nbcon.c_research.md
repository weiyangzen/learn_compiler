# Research: sources/linux/kernel/printk/nbcon.c

## Purpose
`nbcon.c` implements printk support for non-blocking consoles that do not depend on the legacy `console_lock` ownership model. It provides atomic ownership, priority-based takeover, panic/emergency flushing, per-console printer kthreads, driver unsafe-section APIs, and integration hooks for the legacy flushing loop.

## Important APIs/Data Structures
- `struct nbcon_state` is stored atomically inside `struct console` and carries owner priority, owning CPU, requested handover priority, unsafe state, and unsafe takeover state.
- `struct nbcon_context` tracks a console acquisition attempt, priority, sequence, buffers, backlog, spin-wait budget, and unsafe takeover permission.
- `struct nbcon_write_context` is passed to console driver callbacks with output buffer metadata and optional execution context.
- `nbcon_seq_read()`, `nbcon_seq_force()`, and `nbcon_seq_try_update()` manage per-console ringbuffer sequence progress.
- `nbcon_context_try_acquire_*()` implements direct acquire, friendly handover, and panic-only hostile takeover.
- `nbcon_enter_unsafe()`, `nbcon_exit_unsafe()`, `nbcon_can_proceed()`, and `nbcon_reacquire_nobuf()` are exported driver-facing ownership helpers.
- `nbcon_emit_next_record()` formats a printk record and calls `write_atomic()` or `write_thread()`.
- `nbcon_kthread_create()`, `nbcon_kthread_stop()`, and `nbcon_kthreads_wake()` manage threaded normal-priority printing.
- `nbcon_atomic_flush_pending()` and `nbcon_atomic_flush_unsafe()` implement direct atomic flushing, including panic hostile takeover mode.
- `nbcon_device_try_acquire()`/`nbcon_device_release()` and `nbcon_kdb_try_acquire()`/`nbcon_kdb_release()` protect non-printing device activity and kdb output.

## Control Flow
Acquisition starts by reading the atomic console state. A higher-priority context first attempts direct acquire if the console is unowned or safely owned by a lower priority. If the lower-priority owner is inside an unsafe section, the requester can set `req_prio` and spin briefly for a friendly handover. During final panic flushing, a panic-priority context may perform an unsafe hostile takeover when explicitly permitted. Once acquired, the context selects panic-private or console-private formatting buffers and starts from the console sequence number.

Printing reads the next record via `printk_get_next_message()`, handles dropped and replay markers, exits unsafe formatting state, calls the driver callback, then re-enters unsafe state to update dropped counts and sequence numbers. Threaded printing waits on `rcuwait`, skips work during emergency or panic, and prints with `write_thread()`. Atomic flushing iterates usable nbcon consoles and prints through `write_atomic()` up to a stop sequence. Emergency enter/exit changes per-CPU nesting and global emergency counts so printk calls can prefer direct flushing and wake threads after emergency mode ends.

## Dependencies
- Uses console core APIs and fields from `struct console`, including `CON_NBCON`, `CON_BOOT`, `write_atomic`, `write_thread`, `device_lock`, `device_unlock`, `rcuwait`, `irq_work`, `pbufs`, and private nbcon state fields.
- Uses `printk_ringbuffer.h` APIs such as `prb_read_valid()`, `prb_next_reserve_seq()`, `prb_first_valid_seq()`, and sequence conversion helpers.
- Uses `internal.h` for shared flush policy, buffers, message formatting, console locks, panic flags, and globals.
- Depends on kthread, irq_work, panic, kdb, percpu, preemption, scheduler, and memory allocation APIs.

## Integration Points
- `printk.c` calls nbcon allocation/free during console registration and unregistration.
- `printk.c` routes console output through `nbcon_atomic_flush_pending()`, `nbcon_kthreads_wake()`, or `nbcon_legacy_emit_next_record()` depending on `printk_get_console_flush_type()`.
- Console drivers call exported nbcon unsafe-section and device acquisition helpers around hardware access.
- Kdb can acquire nbcon consoles for direct atomic output without storing messages in the ringbuffer.

## Risks
- Ownership and handover depend on atomic compare-exchange state transitions; subtle ordering mistakes can duplicate output, lose ownership, or leave a console permanently unsafe.
- Hostile unsafe takeover is intentionally panic-only and can leave the console in an unsafe state until reinitialized.
- Driver callbacks must honor `nbcon_can_proceed()` and unsafe-section contracts; continuing after ownership loss can corrupt hardware access or buffers.
- Atomic flushing disables IRQs because it does not hold driver locks; callback implementations must avoid operations that can deadlock in that context.
- Boot consoles block nbcon threaded/atomic independence because boot and real consoles may share hardware.

## Test/Build Signals
- nbcon consoles must provide `write_thread`, `device_lock`, and `device_unlock`; allocation warns and fails otherwise.
- Normal operation should create `pr/<name><index>` kthreads once printk kthreads are ready and no boot console remains.
- Panic tests should show nbcon atomic output before legacy panic synchronization is allowed.
- Emergency sections should suppress kthread printing while active and wake threads on final exit.
- Driver tests should cover ownership loss from `nbcon_enter_unsafe()`/`nbcon_exit_unsafe()` and reacquire paths.
