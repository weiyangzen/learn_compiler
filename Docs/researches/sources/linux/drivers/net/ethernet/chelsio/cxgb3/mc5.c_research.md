# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/mc5.c

## Purpose

This file initializes and monitors the Chelsio T3 MC5 TCAM used for offload connection lookup, server/filter/routing regions, and TCAM-backed protocol searches. It programs supported IDT TCAM variants, clears data/mask arrays, configures lookup masks and commands, and escalates fatal MC5 interrupt conditions.

## Important APIs and Data Structures

- `t3_mc5_prep()` derives MC5 part type, mode, and TCAM size from `A_MC5_DB_CONFIG`.
- `t3_mc5_init()` resets the TCAM, lays out routing/filter/server table indices, enables parity, enters DBGI mode, dispatches part-specific initialization, and returns to M-Bus mode.
- `t3_mc5_intr_handler()` reads `A_MC5_DB_INT_CAUSE`, updates `mc5->stats`, logs alert-level errors, triggers `t3_fatal_err()` for fatal parity conditions, and clears causes.
- Part-specific helpers `init_idt52100()` and `init_idt43102()` program latency, command registers, GMR/SCR/SSR/LAR state, and initialize data/mask arrays for IDT 75P52100 and 75N43102 TCAMs.
- `init_mask_data_array()` clears TCAM data entries and initializes masks, with special server/routing region masks.
- `mc5_cmd_write()`, `mc5_write()`, and `dbgi_wr_data3()` are the low-level DBGI command/data helpers.

## Control Flow

`t3_mc5_prep()` is called during adapter preparation to populate the `struct mc5` descriptor. Later, once OS/protocol configuration values are known, `t3_mc5_init()` validates requested server/filter/route counts, resets the TCAM, writes table boundaries, enables parity, sets DBGI request address high words to zero, and enters DBGI mode. It branches on `part_type`: IDT 75P52100 uses 52100 command encodings and 144-bit LAR setup, while IDT 75N43102 uses 43102 command encodings and different GMR/SCR layouts. Both paths finish by clearing the data array and programming masks. Interrupt handling is independent and can call `t3_fatal_err()` if MC5 reports fatal parity errors.

## Dependencies

This file depends on `common.h` for `struct adapter`, `struct mc5`, logging macros, T3 revision values, `t3_read_reg()`, `t3_write_reg()`, `t3_wait_op_done()`, and `t3_fatal_err()`. It depends on `regs.h` for MC5 register offsets and bitfield helpers.

## Integration Points

- Adapter initialization code calls `t3_mc5_prep()` and `t3_mc5_init()` when offload/TCAM resources are configured.
- `cxgb3_offload.c` uses `t3_mc5_size(&adapter->mc5)` indirectly through control requests to calculate TID and server-TID ranges.
- The main interrupt path dispatches MC5 causes to `t3_mc5_intr_handler()`.
- Fatal MC5 errors integrate with the adapter reset path in `cxgb3_main.c` through `t3_fatal_err()`.

## Risks

- TCAM size and table-boundary math must keep routes, filters, servers, and minimum TIDs from overlapping; invalid counts are rejected, but bad caller assumptions can disable offload capacity.
- Part-type programming is hardware-specific. Unsupported `part_type` returns `-EINVAL`; incorrect detection would skip required TCAM setup.
- Initialization loops write every data and mask entry; timeouts from `mc5_write()` abort setup and can leave the TCAM partially initialized.
- `MAX_ROUTES` is capped at 2048 independent of TCAM size.
- Parity errors are fatal when parity is enabled, so spurious or uncleared causes can force adapter reset.

## Test and Build Signals

Build coverage requires `regs.h` MC5 macros and `struct mc5` definitions to match this implementation. Runtime signals include successful `t3_mc5_init()` during adapter bring-up, correct offload TID/server/filter ranges, no TCAM write timeouts in logs, MC5 interrupt counters incrementing for injected conditions, and fatal parity paths causing the expected adapter reset workflow.
