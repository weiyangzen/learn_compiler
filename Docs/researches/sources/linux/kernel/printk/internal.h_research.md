# Research: sources/linux/kernel/printk/internal.h

## Purpose
`internal.h` is the shared private interface for the printk subsystem. It centralizes constants, record flags, buffer/message structures, console flush policy, nbcon declarations, sysctl hooks, and stubs for configurations where printk support is disabled.

## Important APIs/Data Structures
- `con_printk()` formats console-specific status messages and distinguishes legacy, boot, and nbcon consoles.
- `force_legacy_kthread()` is true on `CONFIG_PREEMPT_RT`, forcing legacy printing into a dedicated kthread.
- `enum printk_info_flags` defines stored record flags: `LOG_FORCE_CON`, `LOG_NEWLINE`, and `LOG_CONT`.
- `PRINTK_PREFIX_MAX`, `PRINTK_MESSAGE_MAX`, and `PRINTKRB_RECORD_MAX` size formatted prefixes, output buffers, and reserved ringbuffer records.
- `struct console_flush_type` describes the chosen flush paths: nbcon atomic, nbcon offload, legacy direct, and legacy offload.
- `printk_get_console_flush_type()` selects flush behavior from current priority, console availability, boot console state, panic state, kthread availability, and irq-work blocking.
- `struct printk_buffers` owns output and scratch buffers for formatting records.
- `struct printk_message` carries a formatted record, sequence, dropped count, and optional execution context.
- Function declarations connect `printk.c`, `nbcon.c`, `index.c`, sysctl code, and ringbuffer support.

## Control Flow
Most logic is declarative or inline. The main active path is `printk_get_console_flush_type()`: it clears the result, checks `nbcon_get_default_prio()`, and then enables direct or offloaded flushing according to normal, emergency, or panic context. Panic mode prevents offload and can suppress legacy direct flushing until `legacy_allow_panic_sync` permits it when nbcon atomic flushing is active.

## Dependencies
- Includes console, type, and sysctl kernel headers.
- Depends on `CONFIG_PRINTK`, `CONFIG_SYSCTL`, `CONFIG_PREEMPT_RT`, `CONFIG_PRINTK_CALLER`, `CONFIG_PRINTK_EXECUTION_CTX`, and `CONFIG_SMP`.
- References `struct printk_ringbuffer`, `struct dev_printk_info`, `struct console`, and nbcon priority definitions.
- Declares globals defined primarily in `printk.c` and functions implemented in `printk.c` and `nbcon.c`.

## Integration Points
- `printk.c` implements `vprintk_store()`, `vprintk_default()`, `printk_get_next_message()`, console prepend helpers, and many global console-state variables declared here.
- `nbcon.c` implements the nbcon functions declared here and consumes `printk_get_next_message()` and shared buffers.
- `index.c` uses `printk_parse_prefix()` from this interface to display indexed format strings consistently.
- Sysctl support uses `printk_sysctl_init()` and `devkmsg_sysctl_set_loglvl()` declarations when enabled.

## Risks
- Flush policy is highly configuration and state dependent; incorrect global flags such as `have_boot_console`, `have_nbcon_console`, or `console_irqwork_blocked` can route printing to an unsafe or unavailable path.
- Buffer size constants are shared contracts with ringbuffer and console output code; changing them can truncate messages or break assumptions.
- The disabled-`CONFIG_PRINTK` stubs must remain consistent with always-built code in `printk.c`.
- Panic handling relies on subtle ordering between nbcon atomic flushing and legacy console synchronization.

## Test/Build Signals
- Builds should pass with `CONFIG_PRINTK=y` and `CONFIG_PRINTK=n`, proving declarations and stubs match call sites.
- PREEMPT_RT builds should route legacy printing through kthread paths because `force_legacy_kthread()` returns true.
- Panic, emergency, boot-console, and nbcon configurations should exercise all `console_flush_type` combinations.
