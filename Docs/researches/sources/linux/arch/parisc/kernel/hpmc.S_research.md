# Research: sources/linux/arch/parisc/kernel/hpmc.S

## Purpose
`hpmc.S` is the High Priority Machine Check (HPMC) entry handler. It captures firmware PIM data, resets I/O, reinitializes enough execution context to return into the generic trap path in virtual mode, and falls back to machine reset if recovery fails.

## Important APIs/data structures
- `os_hpmc`: main HPMC entry point.
- `hpmc_pim_data`: architected buffer storing PIM data returned by firmware.
- `hpmc_iodc_buf`: large aligned buffer used to load and execute console IODC code.
- `hpmc_raddr`: scratch return-address/result buffer for firmware calls.
- Reused `toc_stack` as `hpmc_stack`.
- External `intr_save` is the C/asm trap-save path used after recovery.

## Control flow
- On entry, `arg0` contains the `PDCE_PROC` address; the handler saves it in `%r3`.
- It disables nested HPMCs by incrementing the checksum field in the current IVA image.
- It switches to a dedicated stack, turns off PSW M and turns on PSW Q, then re-enters at `os_hpmc_1`.
- Recovery sequence:
  - `PDC_PIM/PDC_PIM_HPMC` copies HPMC processor state into `hpmc_pim_data`.
  - `PDC_IO` performs I/O reset/logging.
  - `PDC_IODC/PDC_IODC_READ` loads console IODC into `hpmc_iodc_buf`.
  - The loaded IODC `ENTRY_INIT_MOD_DEV` is called to initialize the console.
  - Kernel page tables and SRs are reinstalled, stack is converted to virtual, and control branches into `intr_save` with trap code `1`.
- If any crucial firmware step fails, `os_hpmc_fail` tries `PDC_BROADCAST_RESET`; if that returns, it writes the broadcast reset command directly to I/O space and spins.

## Dependencies
- PDC firmware entry from `PDCE_PROC`.
- Page-zero console HPA/SPA/path offsets.
- `swapper_pg_dir` and `intr_save` from the normal kernel runtime.
- PA-RISC PSW and assembly support macros.

## Integration points
- The generic trap path receives control after `intr_save`, which allows later C code to dump registers/stacks using the recovered state.
- `firmware.c` provides higher-level reset helpers elsewhere, but this file performs the raw emergency sequence itself because it executes before the normal kernel environment is trustworthy.

## Risks
- The comments explicitly note missing MP synchronization and lack of system-state validation before returning to the fault path.
- The handler runs in a degraded machine-check context, uses callee-saved registers without preserving them, and relies on firmware calls succeeding with PSW M disabled.
- If the reset paths fail, the CPU may spin indefinitely after issuing hardware reset commands.

## Test/build signals
- This code is only exercised during HPMC events, so normal testing gives little coverage.
- Practical signals are successful PIM capture and trap-path entry during induced or real machine checks, plus correct reboot behavior on unrecoverable failure.
- The heavy inline comments document expected return codes and ordering constraints, especially that `PDC_PIM` must precede `PDC_IO` on some systems.
