# Research: sources/linux/drivers/char/nwbutton.c

## Purpose
Implements the NetWinder front-panel button driver. It counts button presses in a timed sequence, exposes the resulting count through a misc device, and lets other kernel code register callbacks for specific press counts.

## Important APIs/Data Structures
- `button_add_callback()` / `button_del_callback()`: exported-style internal API for registering actions keyed by press count.
- `button_handler()`: IRQ handler for the NetWinder button.
- `button_sequence_finished()`: timer callback that finalizes a press sequence, triggers callbacks, optionally asks init to reboot, and wakes blocked readers.
- `button_callback_list[32]`: static callback table.
- `button_wait_queue` and `button_output_buffer`: handoff from IRQ/timer context to blocking readers on `/dev/nwbutton`.

## Control Flow
- `nwbutton_init()` verifies `machine_is_netwinder()`, registers the misc device, and requests `IRQ_NETWINDER_BUTTON`.
- Each interrupt increments `button_press_count` and rearms `button_timer` for `bdelay` jiffies.
- When the timer expires, `button_sequence_finished()` treats the gap as the end of the sequence, runs matching callbacks, emits `"N\n"` into the output buffer, optionally sends `SIGINT` to `cad_pid`, resets the counter, and wakes readers.
- `button_read()` sleeps on the wait queue until a sequence completes, then copies the buffered count to userspace.

## Dependencies
- Hardware dependency on NetWinder platform detection and button IRQ wiring.
- Uses misc core, timers, wait queues, and `kill_cad_pid()` for the optional reboot path.

## Integration Points
- User-visible interface is `/dev/nwbutton` with blocking reads that return the completed press count.
- Other kernel components can integrate through `button_add_callback()` / `button_del_callback()` to react to button sequences.

## Risks
- The file explicitly notes missing locking around callback registration and callback table mutation; races are possible between registration, deregistration, and timer processing.
- `button_read()` does not loop around `prepare_to_wait()` for spurious wakeups.
- Static global state means only one system-wide consumer model exists.

## Test/Build Signals
- Registered by `module_init(nwbutton_init)` and gated by `machine_is_netwinder()`.
- Optional reboot semantics depend on `CONFIG_NWBUTTON_REBOOT`.
- No dedicated tests are present; the locking FIXME is the clearest maintenance signal.
