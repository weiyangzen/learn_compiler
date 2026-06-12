# Research: sources/linux/drivers/ufs/core/ufs-debugfs.c

## Purpose
`ufs-debugfs.c` implements UFS debugfs support for controller statistics, saved error injection, exception-event mask/rate control, and TX equalization visibility/retraining controls.

## Important APIs/Data Structures
- Public lifecycle and event APIs: `ufs_debugfs_init()`, `ufs_debugfs_exit()`, `ufs_debugfs_hba_init()`, `ufs_debugfs_hba_exit()`, and `ufs_debugfs_exception_event()`.
- `struct ufs_debugfs_attr` describes per-file debugfs attributes with name, mode, and file operations.
- File operations include seq-file readers for stats, saved errors, TX EQ params, TX EQTR records, and a write-capable `tx_eq_ctrl` file.
- Uses HBA fields such as `debugfs_root`, `ufs_stats.event`, `ee_usr_mask`, `ee_drv_mask`, `debugfs_ee_rate_limit_ms`, `debugfs_ee_work`, TX EQ caps, and `tx_eq_params[]`.

## Control Flow
- Module init creates the global `ufshcd` debugfs root; exit removes it recursively.
- Per-HBA init sets a default exception-event rate limit, initializes delayed work, creates an HBA directory, attaches `struct ufs_hba` to the directory inode, and creates basic files.
- Exception events temporarily mask user-selected exception bits, write EE control, and schedule delayed work to restore EE control after the configured rate limit.
- TX equalization debugfs directories are created per HS gear when `UFSHCD_CAP_TX_EQUALIZATION` is present; HS-G4 and higher also expose EQTR records and retraining control.
- User-accessing writes use `host_sem`, runtime PM get/put, and `ufshcd_is_user_access_allowed()` to avoid touching hardware while shutdown or suspended in unsafe state.

## Dependencies
Depends on Linux debugfs, seq_file, runtime PM wrappers from `ufshcd-priv.h`, UFS core helpers for EE control and TX EQ, and UFS HBA/device state from `<ufs/ufshcd.h>`.

## Integration Points
It provides operator-facing diagnostics under debugfs and hooks into the UFS exception-event path to rate-limit recurring events. It also integrates with `ufs-txeq.c` through `ufshcd_retrain_tx_eq()`, `ufshcd_is_txeq_presets_used()`, and TX EQ parameter state.

## Risks
Debugfs write paths can mutate saved error state, exception-event masks, and TX EQ training, so access gating and runtime PM handling are critical. String-based dispatch on debugfs file names is brittle if attributes are renamed. TX EQ record printing assumes capability bitmaps and lane counts match allocated arrays.

## Test/Build Signals
Builds only with `CONFIG_DEBUG_FS` through `ufs-debugfs.o`. Runtime signals include `/sys/kernel/debug/ufshcd/<dev>/stats`, writable `saved_err`, `exception_event_mask`, and TX EQ directories on capable hardware. Exercise repeated exception events to verify rate-limit restore work runs and teardown cancels delayed work.
