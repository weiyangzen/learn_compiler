# Research: sources/linux/drivers/mmc/core/mmc_test.c

## Purpose
`mmc_test.c` is a debug/test MMC driver that binds to MMC and SD cards and exposes debugfs controls for running functional, alignment, error-path, performance, reset, command-during-transfer, and retuning tests against a real card. It is intended for host/card validation and can perform destructive media operations in a bounded test area.

## Important APIs and Data Structures
- Module lifecycle registers `struct mmc_driver mmc_driver` through `mmc_test_init()` and unregisters it in `mmc_test_exit()`.
- Core test state is held by `struct mmc_test_card`, `struct mmc_test_area`, `struct mmc_test_mem`, `struct mmc_test_transfer_result`, and `struct mmc_test_general_result`.
- `struct mmc_test_case` maps names to optional `prepare`, `run`, and `cleanup` callbacks.
- `mmc_test_cases[]` is the central registry of all runnable tests.
- Debugfs files are tracked with `struct mmc_test_dbgfs_file`; `test` accepts a test number and reports results, while `testlist` enumerates cases.

## Control Flow
- On probe, the driver accepts only MMC/SD cards, rejects SDUC, creates debugfs files, and disables CMDQ if enabled so tests can issue direct commands safely.
- Writing a number to debugfs `test` allocates a `mmc_test_card`, clears prior results for the card, optionally allocates highmem pages, locks `mmc_test_lock`, and calls `mmc_test_run()`.
- `mmc_test_run()` claims the host, iterates `mmc_test_cases[]`, runs prepare/run/cleanup callbacks, records result containers, and logs human-readable outcomes.
- Transfer helpers prepare SBC/CMD/DATA/STOP structures, issue blocking or non-blocking MMC requests, wait for busy completion, check expected errors, and measure throughput/IOPS.
- Performance tests allocate a scratch area, map scatterlists of varying block sizes and segment counts, then run sequential/random read/write/trim profiles.
- Command-during-transfer tests start ongoing reads or writes and issue status or other commands while the transfer is active, with CMD23 and non-blocking variants.
- Remove and module exit free results and debugfs files, and remove re-enables CMDQ when it was disabled by probe.

## Dependencies
- Depends on MMC card/core/host APIs, block command opcodes from `<linux/mmc/mmc.h>`, debugfs, seq_file, user-copy helpers, scatterlist, lists, and module support.
- Uses command helpers from `mmc_ops.h`, including CMDQ enable/disable and low-level request behavior.
- Integrates with core bus driver registration through `mmc_register_driver()`.

## Integration Points
- Debugfs under each card root is the user-facing control plane.
- It exercises the same host/card request machinery used by normal block I/O, making it a validation tool for host drivers.
- It intentionally manipulates media state through erase/fill/read/write preparation and cleanup helpers.
- It temporarily disables eMMC CMDQ and restores it on removal through `card->reenable_cmdq`.

## Risks
- Tests can overwrite card contents in the selected area and are unsuitable for arbitrary mounted media without care.
- Host claiming and global mutexing reduce concurrency but long-running performance tests still interact with removal, PM, and error recovery paths.
- The test registry includes unsupported markers for host/card limits; misclassifying capability checks can produce false failures.
- Non-blocking and command-during-transfer tests stress race-prone host behavior.
- Result lists and debugfs file tracking must be cleaned on card removal and module unload to avoid stale card pointers.

## Test and Build Signals
- Build requires debugfs, MMC core driver registration, highmem conditionals, scatterlist, and seq_file APIs.
- Runtime signal is creation of `test` and `testlist` debugfs files for MMC/SD cards.
- Writing `0` to `test` runs all cases; writing a numbered case runs a single test. Output records result codes and optional performance rows.
- Logs from `mmc_test_run()` are the main pass/fail channel; cleanup warnings indicate media-reset or erase/fill failures.
