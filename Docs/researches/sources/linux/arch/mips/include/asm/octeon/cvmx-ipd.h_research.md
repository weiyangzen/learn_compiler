# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-ipd.h

## Purpose
Provides the programmable interface to the Octeon Input Packet Data unit. Unlike the pure `*-defs` header, this file contains the helper-layer inline routines that actually configure, enable, disable, and drain IPD hardware.

## Important APIs/Data Structures
- `enum cvmx_ipd_mode` describes where packet data blocks are cached: all DRAM, all L2, or mixed first/second-block policies.
- Type aliases such as `cvmx_ipd_mbuff_first_skip_t`, `cvmx_ipd_first_next_ptr_back_t`, and their second/not-first variants normalize the union names from `cvmx-ipd-defs.h`.
- Inline operational routines are `cvmx_ipd_config`, `cvmx_ipd_enable`, `cvmx_ipd_disable`, and `cvmx_ipd_free_ptr`.
- The file depends heavily on unions like `cvmx_ipd_ctl_status`, `cvmx_ipd_ptr_count`, `cvmx_ipd_wqe_ptr_valid`, `cvmx_ipd_pkt_ptr_valid`, and PIP reset state.

## Control Flow
`cvmx_ipd_config` writes the first-buffer skip, non-first-buffer skip, packet buffer size, back-pointer values, WQE pool selection, and cache/backpressure policy into the appropriate CSRs in a fixed sequence. `cvmx_ipd_enable` reads `CVMX_IPD_CTL_STATUS`, warns if IPD is already enabled, sets `ipd_en`, and conditionally enables the `len_m8` fix for non-CN38XX pass 2 parts. `cvmx_ipd_disable` clears only the enable bit. `cvmx_ipd_free_ptr` is the most complex path: it checks model restrictions, reads pointer counts, handles the `NO_WPTR` mode distinction between packet-pool and WQE-pool ownership, drains prefetched WQEs, drains WQE FIFO entries, frees prefetched packets, drains per-port prefetched packets, drains holding FIFOs, drains packet FIFOs, and finally issues IPD and PIP resets to flush residual state.

## Dependencies
- Includes `octeon-feature.h`, `cvmx-ipd-defs.h`, and `cvmx-pip-defs.h`.
- Depends on CSR helpers such as `cvmx_read_csr`, `cvmx_write_csr`, `cvmx_dprintf`, and address conversion helpers like `cvmx_phys_to_ptr`.
- Depends on FPA pool constants and `cvmx_fpa_free`, plus model-detection macros such as `OCTEON_IS_MODEL` and `octeon_has_feature`.

## Integration Points
- Used by the global packet-input initialization path before interface-specific helper enable steps.
- The drain/reset helper is a shutdown or recovery integration point for FPA pool teardown and packet-path reset sequencing.
- The optional `LEN_M8` behavior ties this file to silicon-revision-specific compatibility handling.

## Risks
- `cvmx_ipd_free_ptr` manipulates live hardware FIFOs and frees memory back to pools; ordering mistakes here can leak buffers, double-free WQEs, or reset the packet path while ownership is still ambiguous.
- The `NO_WPTR` branch changes which pool a pointer belongs to, so model- or mode-detection mistakes are especially dangerous.
- Resetting IPD and PIP at the tail of the drain path is a global side effect that must not race with active traffic.

## Test/Build Signals
- Build signals include successful resolution of the many CSR unions, pool constants, and feature macros.
- Runtime signals are much more important: correct packet reception after `cvmx_ipd_config`, absence of repeated "already enabled" warnings, clean shutdown without leaked packet buffers, and stable behavior across affected chip models.
