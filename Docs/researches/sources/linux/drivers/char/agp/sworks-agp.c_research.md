# Research: sources/linux/drivers/char/agp/sworks-agp.c

## Purpose
`sworks-agp.c` implements AGPGART support for ServerWorks host bridges. Its main distinguishing feature is a two-level GATT layout built from many individually allocated page maps rather than the flat GATT model used by generic helpers.

## Important APIs and Data Structures
- `struct serverworks_page_map` wraps one page of GATT or directory storage in both raw and remapped forms.
- `serverworks_private` stores the ServerWorks companion device, MMIO register mapping, dynamically allocated GATT pages, and BAR offsets for GART/MMIO discovery.
- Two-level page table management lives in `serverworks_create_page_map()`, `serverworks_create_gatt_pages()`, `serverworks_create_gatt_table()`, and corresponding free helpers.
- Core bridge callbacks are `serverworks_fetch_size()`, `serverworks_configure()`, `serverworks_tlbflush()`, `serverworks_insert_memory()`, `serverworks_remove_memory()`, and `serverworks_agp_enable()`.

## Control Flow
- Probe filters host bridges by supported PCI IDs, rejects undocumented CNB20HE hardware, locates companion function 1, derives the MMIO BAR offset from aperture BAR width, allocates a bridge, and registers it.
- `serverworks_create_gatt_table()` creates a top-level page directory, a scratch directory, then enough second-level GATT pages to cover the aperture. It fills unused directory slots with the scratch directory and active slots with real table pages.
- `serverworks_configure()` maps the register block, enables GART cache, writes the top-level GATT base, enables AGP in the companion device, flushes TLB state, records the AGP capability offset, and disables problematic caching bits.
- Insert/remove compute the directory and table slot for each aperture page from the bus address and program per-entry second-level pages accordingly.

## Dependencies
- Depends on AGP core types, PCI access, UC/WB memory attribute changes, jiffies timeout logic, and MMIO register access.
- Uses its own two-level GATT logic because `generic.c` explicitly cannot handle `LVL2_APER_SIZE`.

## Integration Points
- Reuses generic AGP page allocation and generic mode negotiation only where that logic is still valid.
- Companion-device access through `serverworks_private.svrwrks_dev` is essential for AGP capability negotiation and enablement.

## Risks
- Two-level table management is manually allocated and freed, which increases the chance of leaks or partially initialized structures on error paths.
- BAR-width checks reject nonzero high 32-bit MMIO/aperture addresses, so the driver intentionally avoids unsupported 64-bit placements.
- TLB flush depends on polling MMIO bits with long timeouts; hangs or wedged hardware could stall operations for seconds.

## Test/Build Signals
- Runtime probe logs and early rejects are the main compatibility signals.
- Success means the bridge configures MMIO, builds the page-directory hierarchy, and completes `agp_add_bridge()`.
- There are no local tests; negative signals include TLB post-flush or directory-flush timeout messages.
