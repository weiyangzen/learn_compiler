# Research: sources/linux/arch/mips/include/asm/sn/fru.h

## Purpose
This header defines compact fault-confidence data structures used for SGI SN field-replaceable unit diagnostics, covering memory DIMMs, CPUs, and PCI devices.

## Important APIs/Data Structures
The core typedefs are `confidence_t`, `kf_mem_t`, `kf_cpu_t`, and `kf_pci_bus_t`. `kf_mem_t` stores an overall memory confidence plus one confidence byte per DIMM bank up to `MAX_DIMMS`. `kf_cpu_t` breaks CPU confidence down into core, icache, dcache, scache, and system-bus categories. `kf_pci_bus_t` tracks bus-level confidence plus per-device confidence for up to `MAX_PCIDEV` devices.

## Control Flow
There is no executable control flow. The structures imply a diagnostic flow where firmware or kernel health-reporting code assigns confidence levels at different FRU granularities and then consumes those fields for reporting or service decisions.

## Dependencies
The header is largely self-contained and defines its own size limits (`MAX_DIMMS`, `MAX_PCIDEV`). Its semantic dependency is the larger SGI SN FRU/diagnostic stack that interprets these confidence bytes consistently.

## Integration Points
Hardware-inventory, error analysis, or serviceability code can embed these types when recording likely failing components. `klconfig.h` in this subset includes this header, so FRU confidence information is part of the broader SGI hardware configuration schema.

## Risks
The file is simple, but its encoded limits are hardware assumptions. If a system exposes more DIMM banks or devices than the constants allow, the structures cannot represent them. The comments also show some uncertainty about exact sizing, which is a warning that the format was ported with inherited assumptions.

## Test/Build Signals
Build signal: successful inclusion anywhere KLCONFIG or FRU handling is compiled. Runtime validation would come from coherent fault-reporting data where per-DIMM, per-cache, or per-PCI-device confidence levels line up with observed hardware failures.
