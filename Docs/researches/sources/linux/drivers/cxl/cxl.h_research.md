# Research: sources/linux/drivers/cxl/cxl.h

## Purpose

This header is the shared contract for the Linux CXL driver stack. It defines the subsystem object model for ports, decoders, regions, nvdimm bridges, pmem regions, dax regions, and driver registration, and it also codifies major CXL register layouts such as component, HDM decoder, RAS, and mailbox-related register blocks.

## Important APIs/Data Structures

- `struct cxl_decoder`, `struct cxl_endpoint_decoder`, `struct cxl_switch_decoder`, `struct cxl_root_decoder`, `struct cxl_region`, `struct cxl_port`, `struct cxl_dport`, and `struct cxl_ep` are the core topology and address-decoding objects shared across `cxl_acpi`, `cxl_pci`, and `drivers/cxl/core/*`.
- Register and capability macros such as `CXL_HDM_DECODER*`, `CXL_RAS_*`, `CXLDEV_*`, and decoder flag bits describe how implementation files parse hardware state.
- Inline helpers such as `cxl_hdm_decoder_count()`, `eig_to_granularity()`, `eiw_to_ways()`, `granularity_to_eig()`, and `ways_to_eiw()` convert spec encodings into Linux-friendly values.
- Driver-facing entry points such as `cxl_probe_component_regs()`, `cxl_map_component_regs()`, `cxl_map_device_regs()`, `cxl_setup_regs()`, `devm_cxl_add_port()`, `devm_cxl_add_root()`, `devm_cxl_add_dport*()`, and decoder allocation helpers provide the construction hooks used by the implementation files.
- `struct cxl_driver` plus `CXL_DEVICE_*` ids define the internal bus binding model used by `mem.c`, `port.c`, `pmem.c`, and `drivers/dax/cxl.c`.

## Control Flow

This file does not execute control flow itself, but it defines the lifecycles the CXL drivers follow. Platform or PCI discovery code maps register blocks with the `cxl_*regs*` helpers, creates root and port objects, allocates decoders, then higher-level drivers attach memory devices, PMEM regions, and DAX regions using the shared type ids and devm helpers declared here.

## Dependencies

- Kernel infrastructure: `device`, `pci`, `resource`, `range`, `node`, `io`, bitfield helpers, and libnvdimm types.
- Public CXL UAPI and core definitions from `<cxl/cxl.h>`.
- Namespaces implemented elsewhere, especially `drivers/cxl/core/*` and libnvdimm-backed PMEM support.

## Integration Points

- `cxl_pci` uses the register mapping and regblock discovery APIs.
- `cxl_mem` and `cxl_port` consume the topology object definitions and attach memdevs to discovered ports.
- `cxl_pmem` and `dax/cxl` rely on the `struct cxl_region`, `struct cxl_pmem_region`, and `struct cxl_dax_region` definitions and device ids.

## Risks

- The header centralizes many hardware register encodings; mistakes here can misconfigure every consumer.
- Object relationships are cross-subsystem and reference-heavy, so any contract drift between this header and `drivers/cxl/core/*` can cause binding, lifetime, or topology bugs.
- Decoder flag semantics are security- and address-routing-sensitive; misinterpreting them can expose the wrong media type or corrupt region assembly.

## Test/Build Signals

- Build signal: all CXL driver objects compile only if these declarations remain synchronized with `drivers/cxl/core/*`, `mem.c`, `pci.c`, `pmem.c`, and `port.c`.
- Runtime signal: successful port enumeration, decoder creation, and region assembly in the CXL stack indicate that the shared object and register contracts match the hardware and implementation code.

