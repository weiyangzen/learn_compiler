# Research: sources/linux/arch/arm64/include/asm/arch_timer.h

## Purpose
This header provides arm64 low-level accessors and erratum hooks for the architectural timer and counters. It abstracts direct `cnt*` register access, optional enhanced counter virtualization support, and per-CPU workaround dispatch.

## Important APIs/Data Structures
- `struct arch_timer_erratum_workaround` describes per-CPU counter read and event programming overrides.
- `timer_unstable_counter_workaround` is a per-CPU pointer to the active workaround descriptor.
- Core accessors include `arch_timer_read_cntpct_el0`, `arch_timer_read_cntvct_el0`, `arch_timer_reg_write_cp15`, `arch_timer_reg_read_cp15`, `arch_timer_get_cntfrq`, `arch_timer_set_cntkctl`, `__arch_counter_get_cntpct`, and `__arch_counter_get_cntvct`.
- `has_erratum_handler` and `erratum_handler` macros select either a workaround hook or the default implementation.

## Control Flow
- Counter read helpers use `ALTERNATIVE` to choose between the ordinary `mrs` path and the stable `CNTPCTSS/CNTVCTSS` system registers when `ARM64_HAS_ECV` is present.
- Register write/read helpers branch on physical versus virtual timer access and use `BUILD_BUG()` for impossible register selectors.
- The `__arch_counter_get_*` helpers read a counter and then call `arch_counter_enforce_ordering` so callers observe the expected ordering semantics.
- Event-stream support is modeled through simple feature-set/get inline helpers.

## Dependencies
- Includes barriers, hwcap and sysreg definitions, jump labels, per-CPU support, and the generic `clocksource/arm_arch_timer.h` interface.
- Works with the alternative framework and per-CPU workaround state maintained elsewhere in the timer subsystem.

## Integration Points
- Used by the arm64 timer driver, sched clock, VDSO timekeeping, and erratum workaround code.
- The erratum structure is the architecture-specific hook point that allows platform or firmware matching code to substitute safe counter reads.

## Risks
- Timer and counter helpers sit on the boundary between correctness and performance; extra barriers hurt hot paths while missing barriers break timekeeping.
- The physical/virtual access switch statements rely on enum values from generic timer code staying aligned with these cases.
- ECV and erratum handling both depend on accurate capability or platform matching.

## Test/Build Signals
- Build-time coverage is broad because many timer and timekeeping paths include this header.
- Runtime validation includes correct monotonic counter reads, timer interrupt programming, and correct behavior on systems with known unstable-counter errata.
