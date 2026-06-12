# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-mio-defs.h

## Purpose
This header defines the Octeon MIO (miscellaneous I/O) CSR map. It covers a wide spread of low-level blocks: boot bus and local bus windows, boot DMA, eMMC/SD (`EMM`), fuse/repair and PLL settings, PTP clocking, QLM configuration, reset control, TWSI/I2C, and two families of UART registers. The file is a register-description contract rather than executable logic.

## Important APIs/data structures
- `CVMX_MIO_*` address macros are the main API. They expose flat CSRs and indexed CSR banks such as:
  - Boot/local bus: `BOOT_REG_CFGX`, `BOOT_REG_TIMX`, `BOOT_LOC_CFGX`, `BOOT_LOC_ADR`, `BOOT_LOC_DAT`, `BOOT_THR`, `BOOT_DMA_*`, `BOOT_ERR`, `BOOT_INT`, `BOOT_PIN_DEFS`.
  - eMMC/SD controller: `EMM_CFG`, `EMM_CMD`, `EMM_DMA`, `EMM_INT`, `EMM_INT_EN`, `EMM_MODEX`, `EMM_SWITCH`, `EMM_RSP_*`, `EMM_BUF_*`, `EMM_WDOG`, `EMM_SAMPLE`.
  - Fuse/repair/PLL: `FUS_*`, `PLL_CTL`, `PLL_SETTING`.
  - Time sync: `PTP_CLOCK_*`, `PTP_TIMESTAMP`, PPS/clock-out increment and threshold registers.
  - Reset and boot straps: `RST_BOOT`, `RST_CFG`, `RST_DELAY`, `RST_CTLX`, `RST_CNTLX`, `RST_INT`, `RST_INT_EN`, `RST_CKILL`.
  - Serial/I2C: `TWSX_*`, `UARTX_*`, and dedicated `UART2_*`.
- Representative data structures:
  - `union cvmx_mio_boot_dma_cfgx` defines the boot DMA transaction contract: `en`, `rw`, `clr`, byte-swap controls, transfer `size`, and target `adr`.
  - `union cvmx_mio_boot_reg_cfgx` and `boot_reg_timx` define local/boot chip-select geometry, bus width, ALE/orbit, timing multipliers, and detailed CE/OE/WE/wait/page timing.
  - `union cvmx_mio_emm_cmd`, `emm_dma`, `emm_rsp_sts`, `emm_switch`, and `emm_modex` define command issue, block DMA, response/error reporting, bus mode switching, and clock/bus-width policy for removable media.
  - `union cvmx_mio_rst_boot` captures hardware strap state such as `lboot`, `rboot`, QLM speeds, clock multipliers, and debug-disable fuses.
  - `union cvmx_mio_rst_ctlx/cntlx` controls per-port reset sequencing and link mode.
  - `union cvmx_mio_twsx_sw_twsi`, `twsx_sw_twsi_ext`, and `twsx_int` encode software-driven TWSI transactions and interrupt/override state.
  - `union cvmx_mio_uartx_*` and `uart2_*` mirror a standard 16550-style UART register model with divisor, FIFO, line-control, modem-control, status, and shadow registers.
- The fuse section is extensive (`fus_dat*`, `fus_prog`, `fus_rcmd`, `fus_wadr`, repair result registers) and indicates this header is also used in manufacturing or very early bring-up paths.
- Many unions define family overlays (`cn30xx`, `cn52xx`, `cn61xx`, `cn63xxp1`, `cn68xxp1`, etc.), especially for boot, reset, and pin-definition registers.

## Control flow
- The header implies several distinct operational flows:
- Boot/local bus:
  1. Configure chip-select regions with `boot_reg_cfgx`/`boot_loc_cfgx`.
  2. Program detailed timings with `boot_reg_timx` or `boot_dma_timx`.
  3. Access mapped devices or issue DMA via `boot_dma_cfgx`.
  4. Observe `boot_dma_intx`, `boot_err`, and `boot_int`.
- eMMC/SD:
  1. Choose per-bus clocking and width via `emm_modex` or `emm_switch`.
  2. Launch a command through `emm_cmd`, optionally coupled to buffer or DMA state.
  3. For data movement, program `emm_dma`.
  4. Poll/interrupt on `emm_int` and inspect `emm_rsp_sts`, `emm_rsp_hi`, and `emm_rsp_lo` for completion and protocol errors.
- Reset/boot sequencing:
  1. Read strap state from `rst_boot`.
  2. Configure reset clearing policy and delays via `rst_cfg` and `rst_delay`.
  3. Drive or observe per-port reset state with `rst_ctlx`/`rst_cntlx`.
  4. Gate link/perst interrupts through `rst_int_en` and service `rst_int`.
- TWSI software transactions:
  1. Fill `twsx_sw_twsi` and optionally `sw_twsi_ext` with address/op/data metadata.
  2. Set the valid bit and let hardware execute.
  3. Observe completion through `twsx_twsi_sw` or `twsx_int`.
- UART operation follows the standard divisor/FIFO/control/status sequence implied by the register model.

## Dependencies
- Relies on shared Octeon definitions not present here:
  - `CVMX_ADD_IO_SEG`.
  - `uint64_t`.
  - `__BIG_ENDIAN_BITFIELD`.
  - Octeon family/revision symbols for overlay naming, even though this file itself mostly does not dispatch in inline functions.
- Requires external CSR read/write helpers and subsystem-specific drivers to turn these definitions into real operations.

## Integration points
- Boot bus and local bus definitions integrate with flash, NAND, NOR, and board-specific bootstrap storage support.
- `EMM` registers integrate with MMC/SD host drivers and boot-from-eMMC paths.
- `FUS_*`, `PLL_*`, and `QLMX_CFG` integrate with low-level silicon setup, fuse programming, repair, and lane configuration code.
- `PTP_*` registers integrate with timekeeping and networking timestamp support.
- `RST_*` integrates with PCIe/QLM or other link-reset orchestration and reboot flows.
- `TWSX_*` integrates with platform I2C/TWSI implementations.
- `UARTX_*`/`UART2_*` integrates with early console and serial drivers.

## Risks
- This file aggregates unrelated hardware blocks, so misidentifying a register family is easy. The cost is high because many registers affect boot media, resets, or fuses.
- Family overlays are significant in boot/reset areas. Using the wrong overlay can misread strap state or assert incorrect reset semantics.
- Fuse programming and repair registers are intrinsically destructive or security-sensitive; the header offers no safeguards.
- `EMM` status/error reporting is dense (`rsp_timeout`, `crc_err`, `bad_sts`, `dbuf_err`, `dma_pend`), so callers need disciplined decoding or they will conflate command, data, and switch failures.
- UART blocks exist in both indexed (`UARTX`) and dedicated (`UART2`) forms with duplicated layouts; maintenance can drift if code special-cases one path incorrectly.

## Test/build signals
- Build signal is straightforward: the header is purely declarative and should compile when included in the Octeon MIPS environment.
- Runtime observability is strong because most subsystems expose explicit completion/error registers:
  - Boot DMA: `boot_dma_intx`, `boot_err`, `boot_int`.
  - eMMC: `emm_int`, `emm_int_en`, `emm_rsp_sts`, `emm_sample`, `emm_wdog`.
  - Reset: `rst_done` fields, `rst_int`, `rst_int_en`.
  - TWSI: `twsx_int`, `twsx_twsi_sw`.
  - UART: `lsr`, `usr`, FIFO levels, and modem status.
- No tests, assertions, or helper wrappers are embedded here. Verification depends on subsystem drivers correctly programming these CSRs and checking the exposed status bits.
