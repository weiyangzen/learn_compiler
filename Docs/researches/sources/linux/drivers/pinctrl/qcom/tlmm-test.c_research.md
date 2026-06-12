# Research: sources/linux/drivers/pinctrl/qcom/tlmm-test.c

## Purpose
This file defines a KUnit-based Qualcomm TLMM interrupt test module. It validates that the shared TLMM driver delivers expected interrupt counts when a selected unused GPIO is driven high or low by directly changing TLMM pull configuration bits.

## Important APIs/Data Structures
- Module parameters `tlmm-test.gpio` and `tlmm-test.name` select the unused GPIO number and optional TLMM register region name.
- `tlmm_suite` stores the ioremapped TLMM base, selected GPIO config register, IRQ number, and precomputed low/high pull register values.
- `struct tlmm_test_priv` tracks hard IRQ and threaded IRQ counts plus operation bitmasks controlling what each handler does.
- `TLMM_TEST_*` flags define handler actions such as count, drive low/high, perform a second delayed transition, or wake the thread.
- `tlmm_test_cases[]` enumerates edge, level, hard-IRQ, threaded-IRQ, in-handler retrigger, and disabled-IRQ delivery cases.

## Control Flow
- Suite initialization verifies `gpio` was provided, finds an allowed TLMM node, maps the requested register resource, creates an IRQ mapping for the selected GPIO, and computes low/high pull values from the selected register.
- Each test allocates fresh `tlmm_test_priv` state in `tlmm_test_init()`.
- Helper functions write the selected GPIO config register with pull-down or pull-up values and read back to flush the write.
- Test cases request hard or threaded IRQs, generate low/high transitions with sleeps or handler-driven transitions, free the IRQ, and assert expected hard/threaded counts.
- Suite exit disposes the IRQ mapping and unmaps the TLMM base.

## Dependencies
- Uses KUnit, Linux GPIO consumer headers, interrupt APIs, OF address/IRQ helpers, pinctrl consumer headers, platform headers, delay helpers, and raw MMIO access.
- Supports only nodes listed in `tlmm_of_match[]`: `qcom,sc8280xp-tlmm` and `qcom,x1e80100-tlmm`.
- Assumes `TLMM_REG_SIZE = 0x1000` and pull encodings `MSM_PULL_DOWN = 1`, `MSM_PULL_UP = 3` are correct for the matched TLMM.
- Depends on the selected GPIO being unused and physically unconnected, as stated in the file comment.

## Integration Points
- Registered by `kunit_test_suites(&tlmm_test_suite)` under the suite name `tlmm-test`.
- Integrates with device tree dynamically rather than through test-specific phandles: it finds TLMM by compatible and creates an OF IRQ mapping with two cells.
- Exercises the normal TLMM interrupt path by using `request_irq()`, `request_threaded_irq()`, `disable_irq()`, `enable_irq()`, and IRQ trigger flags.
- Directly writes TLMM configuration registers, so it bypasses the public pinctrl state API for stimulus generation.

## Risks
- The checked source contains an extra `}` after `tlmm_test_rising()` and a duplicate `unsigned int after_edge;`, which are build-breaking or warning-level signals in this file as presented.
- The test manipulates hardware registers directly; selecting an in-use or connected GPIO can disturb real hardware behavior.
- The low/high generation assumes pull configuration bits alone move the observed line, which requires an unused floating pin and correct SoC pull encoding.
- Timing uses fixed `msleep()` and `udelay()` delays, so slow interrupt delivery or scheduling noise can affect counts.
- Adding a new compatible without validating `TLMM_REG_SIZE` and pull encodings can make the test write incorrect registers.

## Test/Build Signals
- Build signal: this file should compile only when the TLMM KUnit test option and KUnit support are enabled; the duplicate/extra-brace issues in the checked source are immediate syntax/build signals.
- Setup signal: running requires a `tlmm-test.gpio=<n>` module parameter and a matched TLMM node with usable `reg-names`.
- Passing signal: silent tests report zero interrupts, edge/level tests report 10 hard IRQs, threaded tests report 10 hard and 10 threaded IRQs, and disabled-edge delivery reports one interrupt after re-enable.
- Failure signals include missing module parameter, missing TLMM node, missing requested register region, failed `irq_create_of_mapping()`, request IRQ failures, or incorrect interrupt counts.
