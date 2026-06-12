# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-lmcx-defs.h

## Purpose
This header defines the Octeon LMC (DDR memory controller) CSR interface for per-controller instances selected by `block_id`. It is a generated hardware description layer: address macros map logical register names to memory-mapped IO locations, while `union cvmx_lmcx_*` types describe the corresponding 64-bit register layouts for controller configuration, timing, ECC, impedance tuning, training, throttling, and diagnostics.

## Important APIs/data structures
- `CVMX_LMCX_*` macros are the primary API surface. They compute CSR addresses with `CVMX_ADD_IO_SEG(...)`, usually using either `((block_id) & 1) * 0x60000000ull` for older families or `((block_id) & 3) * 0x1000000ull` for newer multi-controller layouts.
- `static inline uint64_t CVMX_LMCX_DUAL_MEMCFG/ECC_SYND/FADR/NXM(unsigned long block_id)` are the only nontrivial functions. They switch on `cvmx_get_octeon_family()` and choose family-specific address strides, hiding CN68XX versus pre-CN68XX layout differences.
- Core configuration structures:
  - `union cvmx_lmcx_config` exposes bring-up and operating state such as `init_start`, `init_status`, `ecc_ena`, `rankmask`, `mirrmask`, `sequence`, `reset`, and refresh/ZQCS cadence fields.
  - `union cvmx_lmcx_control` and legacy `union cvmx_lmcx_ctl`/`ctl1` expose scheduler, throttling, ordering, bank XOR, RDIMM, scrub/scramble, and batching controls.
  - `union cvmx_lmcx_timing_params0` and `timing_params1` hold JEDEC timing fields such as `trp`, `tcke`, `txpr`, `trcd`, `tras`, `trfc`, `tfaw`, and `txpdll`.
  - `union cvmx_lmcx_modereg_params0/1`, `dimmx_params`, `dimm_ctl`, `dual_memcfg`, and `mem_cfg0/1` carry DIMM topology and mode-register programming data.
- Signal-calibration and PHY structures:
  - `comp_ctl`, `comp_ctl2`, `rodt_comp_ctl`, `pll_ctl`, `pll_status`, `dll_ctl`, `dll_ctl2`, `dll_ctl3`, `phy_ctl`, `ddr_pll_ctl`, `delay_cfg`.
  - These define pad control (`pctl`, `nctl`), bypass settings, offset injection, reset bits, and clock/DLL calibration.
- Training and diagnostics structures:
  - Read leveling: `read_level_ctl`, `read_level_dbg`, `read_level_rankx`.
  - Newer read leveling: `rlevel_ctl`, `rlevel_dbg`, `rlevel_rankx`.
  - Write leveling: `wlevel_ctl`, `wlevel_dbg`, `wlevel_rankx`.
  - Fault/ECC visibility: `ecc_synd`, `fadr`, `scrambled_fadr`, `nxm`, `int`, `int_en`.
  - Performance counters: `ifb_cnt`, `ops_cnt`, `dclk_cnt` and their hi/lo legacy splits.
- Nearly every union has family overlays such as `cn30xx`, `cn61xx`, `cn63xxp1`, or `cn68xx`, so the typed layout itself is versioned.

## Control flow
- There is no executable controller logic in this header; the intended control flow is encoded by grouped register sets.
- Controller bring-up is implied by the fields in `config`, `reset_ctl`, `timing_params*`, `modereg_params*`, `comp_ctl*`, and `dll/pll` controls:
  1. Program topology/timing and electrical parameters.
  2. Assert initialization or reset bits such as `init_start`, `reset`, `ddr3rst`, `dreset`, or PLL/DLL bring-up controls.
  3. Poll status fields such as `init_status`, `pll_status`, training `status` fields in `*_rankx`, or TRO counters.
  4. Enable runtime features like ECC, scrambling, and request scheduler options.
- Training workflows are clearly staged:
  - Read-leveling uses `read_level_ctl` or `rlevel_ctl`, inspects `*_dbg`, then consumes per-rank byte delay results from `*_rankx`.
  - Write-leveling uses `wlevel_ctl`, `wlevel_dbg`, and `wlevel_rankx`.
  - Delay/DLL controls (`dll_ctl2`, `dll_ctl3`, `phy_ctl`) support manual offset loading and bypass paths when automatic training is insufficient.
- Error handling is register-driven:
  - Address/syndrome capture via `fadr`, `scrambled_fadr`, and `ecc_synd`.
  - Interrupt gating via `int_en` and event observation via `int`.
  - NXM handling via `nxm` and optional `nxm_write_en` in `control`.

## Dependencies
- Requires Octeon platform definitions outside this file:
  - `CVMX_ADD_IO_SEG` for physical-to-IO-segment address translation.
  - `cvmx_get_octeon_family()`, `OCTEON_*` family constants, and `OCTEON_FAMILY_MASK` for family dispatch.
  - `uint64_t` and endianness selection via `__BIG_ENDIAN_BITFIELD`.
- Consumers also need the usual CSR access helpers from the broader Octeon SDK/Linux MIPS port, since this file only defines addresses and bit layouts.

## Integration points
- Integrated directly with DDR initialization and maintenance code in the Octeon memory-controller path; code using this header will pair these unions with CSR read/write helpers.
- Interacts with board- and SPD-derived DIMM configuration logic through `dimmx_params`, `modereg_params*`, `mem_cfg*`, and timing registers.
- Feeds exception and RAS handling through `ecc_synd`, `fadr`, `scrambled_fadr`, `nxm`, `int`, and `int_en`.
- Connects to system power/performance policy through throttling, batching, auto clock disable, ZQCS, and idle power fields in `control`/`config`.

## Risks
- Family-specific layout drift is the main hazard. The same logical register name can have different stride formulas, reserved fields, or bit allocations across CN3XXX/CN5XXX/CN6XXX/CN68XX variants. Using the generic `s` view on the wrong family can silently misprogram hardware.
- Several controls are high impact: reset, PLL/DLL bypass, offset injection, scramble enable, ECC enable, and rank topology fields can make memory inaccessible if programmed out of sequence.
- Some macros mask `block_id` while the inline helpers do not; caller assumptions about valid controller count matter.
- There is no validation layer in this header. Reserved bits, status-only fields, and sequencing requirements must be handled by the caller.
- The presence of both legacy and newer training interfaces (`read_level_*` versus `rlevel_*`) increases the chance of mixing incompatible flows.

## Test/build signals
- Build signal is mostly structural: this header must compile anywhere `uint64_t`, family constants, and `__BIG_ENDIAN_BITFIELD` conventions are available. The large number of family overlay structs suggests it is generated from a hardware database and intended to be consumed without local edits.
- Runtime validation signals are exposed through status and counter registers rather than tests in the file itself:
  - `init_status`, `pll_status`, `*_rankx.status`, `tro_stat.ring_cnt`, `bist_result`, and `int`/`int_en`.
  - Counter pairs such as `ifb_cnt`, `ops_cnt`, and `dclk_cnt` can be used to confirm activity after initialization.
- No self-tests or compile-time assertions appear here, so correct integration depends on board bring-up code and hardware exercise paths elsewhere in the tree.
