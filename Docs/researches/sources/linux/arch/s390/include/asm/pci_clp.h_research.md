# Research: sources/linux/arch/s390/include/asm/pci_clp.h

## Purpose
Defines the CLP request/response formats and return codes used to enumerate and configure s390 PCI functions through firmware.

## Important APIs/data structures
Important data structures include `struct clp_fh_list_entry`, `struct clp_req_list_pci`, `struct clp_rsp_list_pci`, `struct clp_req_query_pci`, `struct clp_rsp_query_pci`, `struct clp_req_query_pci_grp`, `struct clp_rsp_query_pci_grp`, `struct clp_req_set_pci`, and `struct clp_rsp_set_pci`. Constants cover command codes, return codes, utility-string sizing, and MIO information layout.

## Control flow
The firmware interaction flow is explicit in the structures: list functions with a resume token, query per-function or per-group details, then issue set/enable/disable commands with DMA/GISA parameters. Combined request/response wrapper structs match the block shape expected by the CLP instruction path.

## Dependencies
Depends on the generic CLP block/header definitions from `asm/clp.h` and on PCI constants like `PCI_STD_NUM_BARS`.

## Integration points
Consumed by the implementation behind the CLP helper functions declared in `asm/pci.h`. The decoded fields populate `struct zpci_dev`, MIO capability state, interrupt limits, and DMA address-space metadata.

## Risks
These are firmware ABI layouts, so packing and field semantics must remain exact. Errors in response parsing would misdescribe device resources or state, leading to later DMA/MMIO/IRQ failures that are difficult to trace back to enumeration.

## Test/build signals
Signals come from working PCI discovery and function enablement on real firmware. Because the structs are packed binary contracts, system-level firmware interaction is the key validation path.
