# Research: sources/linux/drivers/char/ipmi/ipmi_si.h

## Purpose
This header defines the contract between IPMI system-interface discovery glue and the shared SI transport engine. It standardizes interface typing, register access callbacks, address metadata, and the exported management functions used by platform-, PCI-, firmware-, and hotmod-based enumerators.

## Important APIs and Data Structures
- `enum si_type`: supported SI protocol engines `SI_KCS`, `SI_SMIC`, and `SI_BT`, plus `SI_TYPE_INVALID`.
- `struct ipmi_match_info`: minimal match payload exposing the SI type; instances like `ipmi_kcs_si_info`, `ipmi_smic_si_info`, and `ipmi_bt_si_info` are exported by `ipmi_si_intf.c`.
- `enum ipmi_addr_space`: `IPMI_IO_ADDR_SPACE` vs `IPMI_MEM_ADDR_SPACE`.
- `struct si_sm_io`: the key handoff structure describing register access methods, mapped address state, spacing/size/shift rules, address provenance, IRQ setup/cleanup hooks, slave address, matched SI type, and owning `struct device`.
- Exported lifecycle APIs such as `ipmi_si_add_smi()`, `ipmi_si_remove_by_dev()`, `ipmi_si_remove_by_data()`, `ipmi_std_irq_setup()`, and init/shutdown helpers for hardcode, platform, PCI, LS2K, and parisc discovery.
- Low-level setup helpers `ipmi_si_port_setup()` and `ipmi_si_mem_setup()`.

## Control Flow
- The header contains declarations only; the intended flow is that discovery code fills a `struct si_sm_io`, points `si_info` at the matched interface type, optionally supplies custom I/O or IRQ setup hooks, and then calls `ipmi_si_add_smi()`.
- Removal paths can later target an interface by its owning device or `(addr_space, si_type, addr)` tuple through the exported helpers.
- Conditional inline stubs hide subsystem-specific init/shutdown functions when certain configs are disabled.

## Dependencies
- `<linux/ipmi.h>`, `<linux/interrupt.h>`, and `<linux/platform_device.h>`.
- The semantics of `struct si_sm_io` fields are shared with `ipmi_si_intf.c` and lower-level state machine handlers declared in other SI files.

## Integration Points
- Included by hardcoded discovery, hotmod parsing, LS2K transport glue, platform probing, and any other source that wants to instantiate an SI transport.
- Acts as the ABI boundary between discovery/probing code and the common SI core.

## Risks
- `struct si_sm_io` is large and semantically dense; partially initialized instances can fail late in `ipmi_si_add_smi()` after significant setup work.
- Addressing fields (`regspacing`, `regsize`, `regshift`) and callback ownership (`io_cleanup`, `irq_cleanup`) require exact pairing across producers and the SI core.

## Test/Build Signals
- Build signal: this header is central enough that enum or structure drift would cascade into many SI-related compile failures.
- Runtime validation comes from successful interface add/remove, IRQ setup, and register I/O behavior in each discovery backend that populates `si_sm_io`.
