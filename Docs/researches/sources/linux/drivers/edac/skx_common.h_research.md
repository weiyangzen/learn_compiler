# Research: sources/linux/drivers/edac/skx_common.h

## Purpose
`skx_common.h` is the contract shared by Intel server EDAC implementations that reuse the Skylake common layer. It defines the topology model (`skx_dev`, `skx_imc`, `skx_channel`, `decoded_addr`, `res_config`), common constants and bit helpers, error-source enums, and the exported helper prototypes needed by both probe-time code and runtime MCE decoding.

## Important APIs/Data Structures
- `GET_BITFIELD()` is the core register-field extraction macro used throughout the Skylake and later Intel EDAC code.
- Topology constants include `SKX_NUM_CHANNELS`, `SKX_NUM_DIMMS`, and their 10nm/HBM counterparts; `NUM_CHANNELS` and `NUM_DIMMS` size the flexible structures conservatively.
- `struct reg_rrl` models retry-read-log register layouts, including per-set offsets, widths, validity bits, and correctable error counter registers.
- `struct skx_dev` owns per-socket resources: bus numbers, PCI helpers, MMIO bases, package/socket IDs, and a flexible array of `struct skx_imc`.
- `struct skx_imc` captures the EDAC-visible controller state: channel arrays, logical/physical MC identity, source ID, HBM flags, MMIO mappings, and the `mem_ctl_info` backpointer.
- `struct decoded_addr` is the canonical error-location container filled by native decode or ADXL decode and later consumed by `skx_mce_output_error()`.
- `struct res_config` abstracts hardware-family resource layout for both PCI-based and MMIO-based Intel server controllers.
- Function-pointer types `get_dimm_config_f`, `skx_decode_f`, and `skx_show_retry_log_f` decouple common logic from family-specific implementations.

## Control Flow
- This header does not implement logic directly, but its types define the flow used by the shared and platform-specific sources.
- Probe code allocates `struct skx_dev` with a flexible number of `skx_imc` entries based on `res_config`.
- Runtime decode fills `struct decoded_addr` in stages: socket/IMC/channel selection, channel-address derivation, rank decode, then row/column/bank extraction.
- Reporting helpers rely on the nested structure layout to find `mem_ctl_info`, DIMM attributes, retry-log buffers, and labels.

## Dependencies
- Pulls in Linux bit helpers and x86 MCE definitions with `<linux/bits.h>` and `<asm/mce.h>`.
- Assumes the EDAC core types (`mem_ctl_info`, `dimm_info`, `device`, `pci_dev`) are visible through includers such as `edac_module.h`.
- The NFIT/NVDIMM and ADXL-aware logic in `skx_common.c` depends on the labels and IDs represented here.

## Integration Points
- Included by `skx_base.c` and `skx_common.c`, and intended for reuse by other Intel server EDAC drivers such as `i10nm_edac` and MMIO-based variants.
- `res_config` is the main extension point: a family-specific driver supplies resource counts, register widths, bus/device identities, and optional DDR5/HBM capabilities through this structure.
- The function prototypes define the stable surface exported from `skx_common.c`.

## Risks
- The structure layout is tightly coupled to register-decoding code; changing array sizes or field semantics would ripple through multiple drivers.
- `struct skx_dev` uses a flexible array member, so callers must size allocations exactly with the intended IMC count.
- Several fields serve dual purposes across PCI-based and MMIO-based drivers via a union in `res_config`; misuse can mix incompatible interpretations.
- The constants `NUM_CHANNELS` and `NUM_DIMMS` are “max of family variants” values, which simplifies shared code but can hide assumptions if a future platform exceeds them.

## Test/Build Signals
- Successful compilation across multiple Intel EDAC modules is the primary build signal; the header explicitly aims to avoid symbol and linkage conflicts when linked into both modules and built-ins.
- Exported prototypes correspond directly to `EXPORT_SYMBOL_GPL` implementations in `skx_common.c`, so missing or mismatched declarations would surface at link time.
- `CONFIG_EDAC_DEBUG` gates debug helper declarations, matching the optional debugfs test path implemented in the shared source.
