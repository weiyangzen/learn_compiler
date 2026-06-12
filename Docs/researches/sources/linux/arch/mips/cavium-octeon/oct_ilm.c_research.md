# Research: sources/linux/arch/mips/cavium-octeon/oct_ilm.c

## Purpose
Implements a small debugfs-backed module that measures Octeon timer interrupt latency and exposes aggregate statistics to userspace.

## Important APIs/Data Structures
- `struct latency_info` stores timer interval, latency extrema, sum, and interrupt count.
- Global state: `static struct latency_info li`, `static bool reset_stats`, and `static struct dentry *dir`.
- Debugfs hooks: `oct_ilm_show()`, `reset_statistics()`, `init_debugfs()`.
- Timer/IRQ logic: `start_timer()`, `disable_timer()`, and `cvm_oct_ciu_timer_interrupt()`.

## Control Flow
Module init creates the `oct_ilm` debugfs directory, requests timer IRQ `OCTEON_IRQ_TIMER0 + TIMER_NUM`, initializes interval values from CPU and IO clock rates, and arms a one-shot CIU timer. Each interrupt optionally resets statistics, otherwise computes latency as the delta between the expected expiration point and the current cycle counter, updates min/max/sum/count, and rearms the timer. The `statistics` debugfs file snapshots `li`, converts cycle counts to nanoseconds, and prints count/avg/max/min. Module exit disables the timer, removes debugfs entries, and frees the IRQ.

## Dependencies
Depends on CIU timer CSRs, Octeon clock helpers, the Linux IRQ and debugfs/seq_file frameworks, and MIPS cycle-counter accessors.

## Integration Points
This module is self-contained but useful as a performance/diagnostic tool when evaluating interrupt latency under different system loads on Octeon hardware.

## Risks
Statistics updates are not locked, so readers can observe slightly inconsistent snapshots. Average calculation divides by `interrupt_cnt`, which assumes at least one interrupt has occurred before reading. The module also hardcodes timer number 3 and a 1 ms interval.

## Test/Build Signals
Successful load creates `debugfs/oct_ilm/{statistics,reset}` and installs the timer IRQ handler. Runtime validation comes from nonzero interrupt counts and changing latency metrics while the module runs.
