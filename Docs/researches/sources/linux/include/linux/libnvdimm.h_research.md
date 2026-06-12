# Research: sources/linux/include/linux/libnvdimm.h

## Purpose
`libnvdimm.h` declares the core interface for the non-volatile DIMM subsystem. It describes NVDIMM buses, DIMMs, interleave sets, regions, bad-range tracking, security operations, firmware activation, persistent-memory mapping, flush behavior, and namespace command sizing.

## Important APIs/Data Structures
`struct badrange` and `struct badrange_entry` track unusable physical ranges. `struct nvdimm_bus_descriptor` describes provider command masks, family masks, module ownership, provider name, firmware ops, and control callbacks. `struct nd_cmd_desc` describes command input/output element sizes. `struct nd_interleave_set`, `struct nd_mapping_desc`, and `struct nd_region_desc` describe region topology and provider data. Security types include `enum nvdimm_security_bits`, `struct nvdimm_key_data`, `enum nvdimm_passphrase_type`, and `struct nvdimm_security_ops`. Firmware activation uses `enum nvdimm_fwa_*`, `struct nvdimm_bus_fw_ops`, and `struct nvdimm_fw_ops`. Public APIs register buses, create/delete DIMMs and regions, query command sizes, manage bad ranges, acquire region lanes, flush persistence domains, and map persistent memory.

## Control Flow
Platform providers register an NVDIMM bus with a descriptor, create DIMMs with command/security/firmware capabilities, then create pmem, blk, or volatile regions from mapping descriptors. Command execution flows through `nvdimm_ctl()`, which resolves the DIMM's bus descriptor and calls `ndctl`. Flush paths route through region-specific or generic flush helpers. Security and firmware activation are delegated through operation tables.

## Dependencies
The header depends on I/O mapping, sizes, spinlocks, kernel types, UUID/GUID types, resources, bios, devices, modules, kobjects, and optional architecture persistent-memory APIs. If `CONFIG_ARCH_HAS_PMEM_API` is absent, cache writeback/invalidate helpers compile to empty functions and PMEM mappings use write-through attributes.

## Integration Points
ACPI NFIT, CXL, and other persistent-memory providers use this API to register NVDIMM topology. The pmem/block namespace layers consume regions created here. Security sysfs/control paths and firmware activation logic call the operation tables declared in this header.

## Risks
Persistent-memory correctness depends on flush and cache-coherency flags matching platform guarantees. Security state flags must prevent access to locked or overwrite-in-progress media. Command buffer sizes are bounded but provider callbacks must still validate envelopes. Bad-range tracking is lock-protected and must remain consistent with namespace exposure.

## Test/Build Signals
Build with libnvdimm, pmem, ACPI NFIT, CXL-region providers, and architectures with/without PMEM APIs. Runtime signals include bus/DIMM/region registration, namespace creation, badblocks handling, flush persistence tests, security command flows, firmware activation state transitions, and command size validation.
