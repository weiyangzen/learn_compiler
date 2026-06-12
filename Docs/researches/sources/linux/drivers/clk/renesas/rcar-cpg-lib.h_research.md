# Research: sources/linux/drivers/clk/renesas/rcar-cpg-lib.h

## Purpose
Declares the shared helper surface implemented by `rcar-cpg-lib.c` for R-Car Gen3/Gen4 clock code. It is a small interface header that exposes the lock, suspend/resume notifier payload, and reusable clock-constructor functions.

## Important APIs and Data Structures
- `extern spinlock_t cpg_lock` exposes the shared register-access lock.
- `struct cpg_simple_notifier` is the data carrier for one-register suspend/resume save-restore.
- Function declarations cover `cpg_simple_notifier_register()`, `cpg_reg_modify()`, `cpg_sdh_clk_register()`, `cpg_sd_clk_register()`, `cpg_rpc_clk_register()`, and `cpg_rpcd2_clk_register()`.

## Control Flow
- The header itself contains no runtime logic.
- Its control significance is architectural: it defines the call boundaries that `rcar-gen3-cpg.c` and `rcar-gen4-cpg.c` rely on for SD/RPC helper registration and synchronized register updates.

## Dependencies
- Depends on the Linux clock, notifier, and spinlock types pulled in transitively by implementation users.
- Is coupled directly to `rcar-cpg-lib.c`; declarations match the helper implementations there.

## Integration Points
- Included by multiple Renesas CPG sources to share helper constructors and the global lock.
- The `__init` annotations on the clock-constructor prototypes signal intended use during early registration paths.

## Risks
- Because the header exposes the lock symbol directly, unrelated code could start depending on internal synchronization details.
- Any signature drift between this header and `rcar-cpg-lib.c` would break several Gen3/Gen4 integration points at compile time.

## Test and Build Signals
- Primary build signal is successful compilation of all CPG users against this shared API.
- There are no direct runtime signals in the header, but any mismatch here would surface quickly as compile or link failures in dependent CPG sources.
