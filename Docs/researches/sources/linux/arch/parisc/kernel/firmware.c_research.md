# Research: sources/linux/arch/parisc/kernel/firmware.c

## Purpose
`firmware.c` is the PA-RISC firmware access layer. It wraps Processor Dependent Code (PDC), IODC console entry points, and PAT firmware services behind C helpers that normalize calling conventions, lock access to shared scratch buffers, and bridge between 32-bit narrow firmware and 64-bit kernels.

## Important APIs/data structures
- `pdc_lock`: global spinlock guarding firmware calls and shared result buffers.
- `pdc_result[]`, `pdc_result2[]`: static aligned scratch/result buffers reused by most wrappers.
- `parisc_narrow_firmware`: 64-bit-kernel state bit indicating whether firmware must be called in narrow mode.
- `mem_pdc_call(...)`: width-selecting macro that dispatches to `real32_call()` or `real64_call()`.
- `set_firmware_width[_unlocked]()` probes firmware capabilities via `PDC_MODEL_CAPABILITIES`.
- Generic wrappers cover major firmware domains: model/cache (`pdc_model_*`, `pdc_cache_info()`), memory (`pdc_mem_*`, `pdc_pat_mem_*`), device discovery helpers (`pdc_system_map_find_*()`, `pdc_pat_cell_*()`), platform control (`pdc_do_reset()`, `pdc_soft_power_*()`), console (`pdc_iodc_print()`, `pdc_iodc_getc()`), and rendezvous/error paths (`__pdc_cpu_rendezvous()`, `pdc_emergency_unlock()`).
- `f_extend()` and `convert_to_wide()` repair addresses/results when narrow firmware returns 32-bit values to a 64-bit kernel.
- `struct narrow_stack` / `struct wide_stack` plus `real32_call()` / `real64_call()` build the real-mode call frames consumed by assembly firmware trampolines.

## Control flow
- Initialization starts with width probing: 64-bit kernels boot assuming narrow firmware, then `set_firmware_width()` issues a model-capabilities call and clears `parisc_narrow_firmware` if wide calls are supported.
- Most wrappers follow one pattern: take `pdc_lock`, marshal arguments into `pdc_result`/`pdc_result2` or caller buffers using `__pa()`, invoke `mem_pdc_call()`, widen/copy results, unlock, return PDC status.
- Some calls branch by platform generation:
  - `__pdc_cpu_rendezvous()` chooses PAT CPU rendezvous or legacy `PDC_PROC`.
  - PAT-specific helpers are compiled only on `CONFIG_64BIT`.
  - BTLB and legacy memory-map helpers reject PA2.0 systems with `PDC_BAD_PROC`.
- Console output bypasses `mem_pdc_call()` and directly invokes `real32_call()` on page-zero IODC entry points, translating `\n` to `\r\n`.
- The file ends by packaging variadic arguments into in-memory stacks and handing off to `real32_call_asm()`/`real64_call_asm()`.

## Dependencies
- Headers: `asm/pdc.h`, `asm/pdcpat.h`, `asm/processor.h`, `asm/page.h`.
- Page-zero firmware vectors such as `PAGE0->mem_pdc`, `PAGE0->mem_cons`, `PAGE0->mem_kbd`.
- External assembly entry points: `real32_call_asm()`, `real64_call_asm()`, `real_stack`, `real64_stack`.
- Callers elsewhere in `arch/parisc/kernel`, especially inventory, boot, reset, console, and SMP code.

## Integration points
- `inventory.c` depends on `pdc_system_map_find_mods()`, `pdc_pat_*()`, `pdc_mem_mem_table()`, and model queries to classify firmware and enumerate memory/devices.
- `head.S` and other boot code rely on page-zero PDC entry configuration that this file later abstracts.
- Panic/HPMC/reset paths can use `pdc_emergency_unlock()`, `pdc_soft_power_button_panic()`, `pdc_do_reset()`, and rendezvous helpers.
- Device/driver code can consume exported helpers such as `pdc_add_valid()`, `pdc_iodc_read()`, `pdc_lan_station_id()`, `pdc_stable_*()`, `pdc_tod_*()`, and `pdc_sti_call()`.

## Risks
- Shared static buffers mean any missing `pdc_lock` coverage corrupts arguments/results across CPUs.
- Narrow/wide conversion is fragile; callers that skip `convert_to_wide()` or `f_extend()` can mis-handle returned addresses on 64-bit kernels.
- Some wrappers assume aligned/size-limited buffers (`pdc_pci_irt()`, stable storage, console buffer); misuse can trigger firmware errors or truncation.
- Several calls are explicitly dangerous in failure paths: malformed chassis log data can crash the machine, stable initialize erases NVRAM, and reset/power controls are destructive.
- `pdc_mem_pdt_read_entries()` warns that narrow firmware with 64-bit kernels is unsupported for that path.

## Test/build signals
- Compile-time feature partitioning is heavy: `CONFIG_64BIT`, `CONFIG_PA20`, `CONFIG_SMP`, `BOOTLOADER`.
- `BUILD_BUG_ON` is not used here, so correctness is mostly runtime/ABI driven.
- Exported symbols and dense comments indicate this file is a foundational arch service layer rather than a self-tested unit.
- Useful runtime signals are boot logs from `setup_pdc()` consumers, console IODC behavior, and successful memory/device inventory on PAT/System Map/Snake firmware.
