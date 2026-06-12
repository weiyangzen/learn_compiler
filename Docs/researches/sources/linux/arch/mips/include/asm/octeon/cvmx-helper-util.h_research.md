# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-helper-util.h

## Purpose
Collects small but central utility helpers for the Octeon packet-I/O stack. The file covers mode-to-string conversion, RED setup, GMX setup, port-number mapping, version reporting, and packet-buffer reclamation.

## Important APIs/Data Structures
- Administrative helpers: `cvmx_helper_interface_mode_to_string`, `cvmx_helper_setup_red`, `cvmx_helper_get_version`, and `__cvmx_helper_setup_gmx`.
- Port-mapping helpers: `cvmx_helper_get_ipd_port`, `cvmx_helper_get_first_ipd_port`, `cvmx_helper_get_last_ipd_port`, `cvmx_helper_get_interface_num`, and `cvmx_helper_get_interface_index_num`.
- `cvmx_helper_free_packet_data(struct cvmx_wqe *work)` is the only nontrivial inline implementation in the file and operates on `struct cvmx_wqe` plus `union cvmx_buf_ptr`.

## Control Flow
Most declarations are pure utility entry points, but `cvmx_helper_free_packet_data` contains real cleanup flow. It reads the buffer count from the WQE, short-circuits for zero-buffer packets, checks whether the first packet buffer aliases the WQE itself under the `NO_WPTR` arrangement, skips that first buffer if necessary, and then walks the linked buffer chain by reading the next-buffer pointer from the word stored before each buffer payload. Each computed start-of-buffer address is returned to the correct FPA pool through `cvmx_fpa_free`.

## Dependencies
- Indirectly depends on types and helpers from `cvmx-helper.h`, especially `struct cvmx_wqe`, `union cvmx_buf_ptr`, `cvmx_fpa_free`, `cvmx_ptr_to_phys`, and `cvmx_phys_to_ptr`.
- `cvmx_helper_get_last_ipd_port` depends on `cvmx_helper_ports_on_interface`, showing a tight contract with the generic helper layer.
- RED setup and GMX setup imply downstream dependencies on IPD/FPA and MAC register programming, even though the implementations are elsewhere.

## Integration Points
- Used across the helper stack by code that needs stable port numbering or buffer cleanup without duplicating packet-walk logic.
- RED and GMX setup functions integrate directly with packet-input tuning and MAC initialization code.
- The version-string helper is a small but useful integration point for diagnostics and support tooling.

## Risks
- `cvmx_helper_free_packet_data` manipulates physical-address arithmetic and pool ownership directly; an incorrect back-pointer interpretation can free the wrong memory.
- The WQE alias case is subtle and hardware-specific, so future edits that simplify the function can easily reintroduce double-free or leaked-buffer bugs.
- Port-number mapping helpers are global conventions; changing their semantics would ripple across PKO, IPD, and link-management code.

## Test/Build Signals
- Compile-time signals include successful type resolution for WQE and buffer-pointer structures.
- Runtime signals are stronger: packet buffer leaks, FPA corruption, RED thresholds not taking effect, or bad port-number translations would all expose problems tied to this header’s contracts.
