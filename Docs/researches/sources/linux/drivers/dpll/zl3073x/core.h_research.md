# Research: sources/linux/drivers/dpll/zl3073x/core.h

## Purpose
This header defines the central shared device structure for the ZL3073x family, plus inline helper APIs that let the rest of the driver reason about references, outputs, synthesizers, pins, and common register operations without duplicating raw hardware arithmetic.

## Important APIs/Data Structures
The core type is `struct zl3073x_dev`, holding the device pointer, regmap, variant info, mailbox mutex, cached `ref[]`, `out[]`, `synth[]`, `chan[]` arrays, the list of DPLL wrappers, monitoring worker state, and devlink parameters such as `clock_id` and `phase_avg_factor`. The header also defines `struct zl3073x_chip_info`, `struct zl3073x_hwreg_seq_item`, flags for chip quirks, exported prototypes for all register helpers, startup/shutdown entry points, and many inline translators like `zl3073x_dev_ref_freq_get()`, `zl3073x_dev_out_synth_get()`, `zl3073x_dev_output_pin_freq_get()`, and `zl3073x_dev_output_pin_is_enabled()`.

## Control Flow
The header itself does not run code, but its inline helpers sit directly in the hot path of pin registration, DPLL mode decisions, property generation, and monitoring. The helpers encapsulate mapping rules such as P/N pin numbering, output-pair sharing, synth-to-output-to-DPLL ownership, and differential/single-ended enablement logic.

## Dependencies
It includes the sub-state headers `chan.h`, `out.h`, `ref.h`, `synth.h`, and the register catalog in `regs.h`. It also depends on kernel worker, list, mutex, and bitfield facilities.

## Integration Points
Every ZL3073x source file includes this header directly or indirectly. It is the main contract between the bus frontends, core startup logic, mailbox-backed state modules, devlink support, firmware flashing code, and the Linux DPLL wrapper layer.

## Risks
Because it centralizes device invariants, any field-layout change in `struct zl3073x_dev` or semantic change in inline helpers has broad blast radius. The output-pin helper logic is especially sensitive because output pairs share one hardware block but appear as two logical pins.

## Test/Build Signals
The header’s correctness is reflected indirectly by broad compile success and consistent runtime behavior across all submodules. Breakage here tends to fan out as many compile errors or as driver-wide logic regressions.
