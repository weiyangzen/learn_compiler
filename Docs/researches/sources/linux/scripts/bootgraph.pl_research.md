# Research: sources/linux/scripts/bootgraph.pl

## Purpose

`bootgraph.pl` converts timestamped `dmesg` initcall output into an SVG timeline showing boot-time initcall and async wait durations.

## Important APIs and Data Structures

- CLI handling uses `Getopt::Long` with `-h/--help` and `--header`.
- Hashes `%start`, `%end`, `%type`, `%pids`, `%pidctr`, and `%rows` track function timing, wait blocks, per-PID grouping, and SVG rows.
- Style arrays define colors for initcalls and async waits.
- Input regexes recognize `calling ...+`, `initcall ... returned`, `async_waiting`, and `async_continuing` lines.

## Control Flow

The script reads stdin, collects start and end timestamps until boot completion markers such as write-protecting or freeing unused memory, and errors out with usage guidance if no initcall data is found. It then emits SVG XML, optionally adds kernel version/date header text, computes a horizontal scale from first to max timestamp, sorts events by start time, and renders rectangles and labels for events longer than dynamic thresholds. Finally it prints a rotated time axis and closes the SVG.

## Dependencies

It depends on Perl, `Getopt::Long`, `uname`, and `date` when `--header` is used. Input requires kernel logs with `CONFIG_PRINTK_TIME` and `initcall_debug` enabled.

## Integration Points

The tool is a diagnostic helper used outside the kernel image: `dmesg | perl scripts/bootgraph.pl > output.svg`. It integrates with kernel initcall debug logging and produces SVG consumable by browsers or graphics tools.

## Risks

SVG content is emitted with raw function names and command output, so unexpected characters are not escaped. Events missing an end timestamp can produce undefined-duration warnings or bad geometry. The script assumes old initcall log formats; logging format changes can make it report no data.

## Test and Build Signals

Signals include successful SVG generation from known initcall-debug logs, a nonzero error with guidance when logs lack required data, sensible row grouping by PID, and visible rectangles/time labels when opened in an SVG viewer.
