# Research: sources/linux/arch/mips/cavium-octeon/csrc-octeon.c

## Purpose
Implements Octeon clocksource registration, CVMCOUNT initialization, scheduler clock reads, and exported busy-wait delay helpers.

## Important APIs/Data Structures
- Key functions: `octeon_setup_delays()`, `octeon_init_cvmcount()`, `octeon_cvmcount_read()`, `sched_clock()`, `plat_time_init()`, `__udelay()`, `__ndelay()`, `__delay()`, `octeon_io_clk_delay()`
- Data structures/types: `union cvmx_mio_rst_boot`, `union cvmx_rst_boot`, `struct clocksource`
- Exported symbols: `__udelay`, `__ndelay`, `__delay`, `octeon_io_clk_delay`

## Control Flow
`octeon_setup_delays()` derives the CPU/IO clock relationship, `octeon_init_cvmcount()` initializes the counter register, `plat_time_init()` registers the clocksource, and the exported delay helpers spin on `read_c0_cvmcount()`.

## Dependencies
- Headers: `<linux/clocksource.h>`, `<linux/sched/clock.h>`, `<linux/export.h>`, `<linux/init.h>`, `<linux/smp.h>`, `<asm/cpu-info.h>`, `<asm/cpu-type.h>`, `<asm/time.h>`, `<asm/octeon/octeon.h>`, `<asm/octeon/cvmx-ipd-defs.h>`, `<asm/octeon/cvmx-mio-defs.h>`, `<asm/octeon/cvmx-rst-defs.h>`
- Representative call dependencies: `octeon_setup_delays()` -> `octeon_get_clock_rate()`, `current_cpu_type()`, `cvmx_read_csr()`; `octeon_init_cvmcount()` -> `octeon_has_feature()`, `asm()`, `local_irq_save()`, `cvmx_read_csr()`, `write_c0_cvmcount()`, `local_irq_restore()`; `octeon_cvmcount_read()` -> `read_c0_cvmcount()`; `sched_clock()` -> `read_c0_cvmcount()`, `asm()`

## Integration Points
Provides the foundational timing services for both generic kernel timekeeping and Octeon-specific IO-delay users.

## Risks
- The code writes architecture or SoC control registers directly, so ordering and constant correctness are critical.

## Test/Build Signals
- Runtime signal: timekeeping depends on the frequency or clocksource setup done here completing successfully.
