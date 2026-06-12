# Research: sources/linux/drivers/char/agp/intel-gtt.c

## Purpose
`intel-gtt.c` implements Intel integrated graphics GTT support behind the legacy AGP interface. It sets up GMCH/GTT state, manages scratch pages and GTT entries, exposes exported helpers for DRM/i915-era consumers, and for old chipsets can masquerade as an AGP bridge through a fake AGP driver.

## Important APIs and Data Structures
- `struct intel_gtt_driver` abstracts chipset generation differences: setup/cleanup, entry encoding, DMA width, allowed memory flags, and chipset flush behavior.
- Global `intel_private` stores MMIO mappings, GTT addresses, scratch page DMA address, stolen-memory size, total/mappable GTT entry counts, and reference counts.
- Exported interfaces include `intel_gmch_probe()`, `intel_gmch_enable_gtt()`, `intel_gmch_gtt_insert_page()`, `intel_gmch_gtt_insert_sg_entries()`, `intel_gmch_gtt_read_entry()`, `intel_gmch_gtt_clear_range()`, `intel_gmch_gtt_get()`, `intel_gmch_gtt_flush()`, and `intel_gmch_remove()`.
- Under `CONFIG_AGP_INTEL`, `intel_fake_agp_driver` provides AGP-core callbacks that wrap GTT entry insertion/removal.

## Control Flow
- `intel_gmch_probe()` finds the matching integrated graphics device, chooses an `intel_gtt_driver`, optionally installs the fake AGP bridge driver for very old generations, reference-counts the singleton state, sets DMA masks, and calls `intel_gtt_init()`.
- `intel_gtt_init()` runs the chipset-specific setup routine, computes mappable and total GTT entry counts, maps GTT MMIO (preferably WC when safe), detects stolen memory, sets up a scratch page, and records the graphics aperture bus address.
- Entry programming paths route through generation-specific `write_entry()` and `read_entry()` callbacks. Higher-level helpers either program pages directly or map them through the DMA API and scatterlists when VT-d/IOMMU handling requires bus addresses distinct from physical ones.
- For AGP consumers, `intel_fake_agp_insert_entries()` validates type/range, lazily clears the fake aperture once, and inserts pages or SG entries into the GTT. Removal clears entries back to the scratch page and unmaps SG state if DMAR was used.
- Cleanup is intentionally singleton-style: `intel_gmch_remove()` decrements a refcount and only tears down device references and scratch state when the last user goes away.

## Dependencies
- Depends on the AGP core, Intel register definitions in `intel-agp.h`, PCI and MMIO services, optional Intel IOMMU support, DMA mapping, scatterlists, and x86 cache attribute helpers.
- The fake AGP path conditionally depends on `CONFIG_AGP_INTEL`; the file is also used directly by graphics components outside AGPGART.

## Integration Points
- Integrates upward with `intel-agp.c` and separately with external consumers through the exported `intel_gmch_*` API family.
- Reuses generic AGP alloc/free helpers for page management even though the hardware interface is really a GTT rather than a conventional AGP aperture.
- Chipset flush resources (`I915_IFPADDR`, `I965_IFPADDR`) show a tight dependency on Intel bridge MMIO layout and on platform resource reservation.

## Risks
- The file is explicitly a historical compatibility layer, so abstractions are mismatched: AGP memory types are overloaded to represent GTT flags.
- Global singleton state means concurrent or repeated probing assumptions are subtle; the refcount prevents double init but also couples unrelated users.
- VT-d handling changes the address programming model, making SG bookkeeping and cleanup correctness critical.
- Generation-specific entry encoding, stolen-memory decoding, and PGETBL sizing are easy to break because they rely on chipset-specific magic values.

## Test/Build Signals
- `CONFIG_AGP_INTEL` changes both code size and behavior; fake AGP callbacks disappear when that config is off, while exported GTT helpers remain.
- Successful runtime signals include `intel_gmch_probe()` choosing the expected generation driver, nonzero GTT size reporting, and successful scratch-page setup.
- There are no dedicated tests here; meaningful validation is through probe logs, GTT mapping correctness, and absence of suspend/resume or IOMMU-related corruption.
