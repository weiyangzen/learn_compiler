# Research: sources/linux/drivers/pci/endpoint/functions/pci-epf-ntb.c

## Purpose
This file implements a PCI endpoint function that emulates Non-Transparent Bridge behavior using two endpoint controller interfaces. It lets two hosts communicate through shared scratchpads, doorbells, memory windows, and link-status notifications backed by endpoint BARs and outbound mappings.

## Important APIs/data structures
- `struct epf_ntb` is the top-level function state: endpoint function, configfs group, memory-window sizes, doorbell/scratchpad counts, and two EPC interfaces.
- `struct epf_ntb_epc` stores per-interface endpoint controller, function numbers, BAR assignments, endpoint features, control region, memory-window allocations, and command polling work.
- `struct epf_ntb_ctrl` is the packed control block visible to hosts with command, status, link state, topology, MW address/size, scratchpad metadata, and doorbell data/offsets.
- Command constants implement configure/teardown doorbell, configure/teardown memory window, link up, and link down.
- Configfs attributes expose `spad_count`, `db_count`, `num_mws`, and `mw1` through `mw4`.

## Control flow
Module init allocates the `kpcintb` workqueue and registers the EPF driver. Probe allocates `struct epf_ntb` and assigns the endpoint header. Bind waits until both primary and secondary EPCs are present, creates per-interface state, selects usable BARs, allocates config/scratchpad memory for each interface, configures BARs, MSI/MSI-X, peer scratchpad BARs, doorbell/memory-window BARs, writes endpoint headers, and starts delayed command polling. The command handler runs every 5 ms, consumes host commands from the visible control block, configures or tears down doorbells and memory windows, and raises link interrupts when both sides request link up. Unbind cancels polling, clears BARs, frees peer memory, and releases config/scratchpad regions.

## Dependencies
- Depends on PCI endpoint controller/function APIs, configfs, workqueues, I/O memory helpers, and endpoint-controller feature reporting.
- Requires two EPC interfaces: primary `epf->epc` and secondary `epf->sec_epc`.
- Requires endpoint controllers with enough BARs and MSI or MSI-X support for doorbells.

## Integration points
- Registered as EPF driver `pci_epf_ntb`.
- Hosts communicate through BAR-visible `struct epf_ntb_ctrl` and scratchpad regions.
- Doorbells use `pci_epc_map_msi_irq()` for MSI or explicit MSI-X table mappings plus `pci_epc_raise_irq()` for link notifications.
- Memory windows map one host's outbound space to the peer host's advertised PCI address.
- Configfs provides per-function sizing before binding.

## Risks
- Command polling through shared memory has no explicit locking with host writes; command/status ordering depends on the simple control protocol.
- BAR selection and fixed-size/alignment handling are complex and endpoint-controller-specific.
- Error cleanup must unwind two interfaces symmetrically; partial bind failures can leave one side configured.
- `epf_ntb_free_peer_mem()` iterates only up to `bar < BAR_MW4`, so the highest optional MW path needs careful review against intended coverage.
- MSI-X mapping uses host-populated table entries and alignment-derived offsets; invalid host programming can make doorbells fail.

## Test/build signals
- Build requires `CONFIG_PCI_EPF_NTB` and endpoint support with configfs.
- Runtime validation should configure both EPC interfaces, set configfs sizing, bind the function, bring both host NTB links up, exchange scratchpad values, ring doorbells, and map/unmap all configured memory windows.
- Useful failure signals include logs for missing EPCs, insufficient BARs, missing MSI/MSI-X support, BAR set failures, doorbell mapping failures, and memory-window size violations.
