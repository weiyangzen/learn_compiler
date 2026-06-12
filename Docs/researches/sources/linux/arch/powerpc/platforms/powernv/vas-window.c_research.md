# Research: sources/linux/arch/powerpc/platforms/powernv/vas-window.c

## Purpose
This is the core PowerNV VAS window manager. It allocates window IDs, maps the HV/UWC MMIO context areas, programs receive and send window registers, manages paste mappings, exposes user-window operations, and tears everything down safely.

## Important APIs/Data Structures
- `struct pnv_vas_window` represents a concrete send or receive window.
- `struct vas_winctx` is the software image of the hardware window-context register set.
- `vas_rx_win_open()` and `vas_tx_win_open()` are the main open APIs.
- `vas_win_close()` is the close path.
- `vas_paste_crb()` submits work to a send window.
- `vas_init_rx_win_attr()` and `vas_init_tx_win_attr()` provide default attribute initialization.

## Control Flow
Window creation starts by validating attributes, locating the owning `vas_instance`, and, for send windows, resolving or referencing the matching receive window. `vas_window_alloc()` assigns a window ID through `ida`, maps the HVWC/UWC BAR slices, and initializes debugfs. The code then fills a `vas_winctx`, resets all valid hardware registers, writes translation, FIFO, credit, notification, and control fields through `init_winctx_regs()`, and finally marks the window open.

Receive windows are registered in both the per-instance `windows[]` table and, for non-user receive windows, the `rxwin[]` coprocessor table. Send windows may additionally map the paste region into kernel address space with `ioremap_cache()`, or capture a task/mm reference for user windows. `vas_paste_crb()` emits a tracepoint, optionally selects the report-enable alias address, executes the low-level paste instruction, and normalizes the return code.

Closing a window reverses the sequence: unmap the paste region, poll until the hardware is not busy, clear `PIN` and `OPEN`, wait for credits to return, remove the window from instance tables, drop paired receive-window references or user-mm references, and free the object.

## Dependencies
- PowerNV VAS instance discovery from `vas.c`.
- MMIO, IDA, task/mm context, and tracepoint infrastructure.
- Low-level copy/paste helpers and the VAS user API registration layer.

## Integration Points
- Exports the primary PowerNV VAS APIs and user-window registration hooks.
- Cooperates with `vas-fault.c` for fault-window IDs, credit return, and PSWID decoding.
- Uses `vas-debug.c` for optional debugfs visibility.

## Risks
- Several operations are polling loops with no bounded retry count, notably credit return and busy-state waits.
- Window-context castout is stubbed, so correctness depends on reinitialization and unpinning being sufficient.
- The implementation supports only a subset of coprocessor and user-window combinations, and many invalid cases return `-EINVAL` or `-ENODEV`.

## Test/Build Signals
- Multiple symbols are exported with `EXPORT_SYMBOL_GPL`, indicating intended cross-file and module consumption.
- Runtime traces are available through the `vas` trace system.
- Correct build behavior depends on the VAS ABI definitions in `<asm/vas.h>` and on Power9 copy/paste instruction support.
