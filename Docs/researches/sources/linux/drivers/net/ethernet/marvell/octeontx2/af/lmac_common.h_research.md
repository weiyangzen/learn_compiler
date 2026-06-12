# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/lmac_common.h

## Purpose
This header defines common data structures and operations shared by CGX and RPM LMAC/MAC drivers in the RVU AF networking stack. It abstracts per-LMAC state, per-MAC operation differences, and parent CGX/RPM device state.

## Important APIs and Data Structures
- `struct lmac` holds per-port command synchronization, firmware response state, link information, DMAC and flow-control resource bitmaps, link-event callback state, parent CGX pointer, type/id/count metadata, pending-command flag, and name.
- `struct mac_ops` is the CGX/RPM abstraction table. It includes static hardware differences such as CSR offsets, interrupt registers, LMAC offsets, feature counts, and function pointers for stats, pause/PFC, PTP, RX/TX enable, loopback, reset, FEC, and X2P reset operations.
- `struct cgx` stores mapped register base, PCI device, CGX ID, LMAC inventory, workqueue state, list linkage, feature flags, selected `mac_ops`, enabled LMAC bitmap, and a mutex for global CSR serialization.
- `typedef struct cgx rpm_t` aliases RPM devices onto the same backing structure.
- Function declarations expose register read/write, LMAC lookup, firmware-interface command send helpers, LMAC validity checks, and RPM ops lookup.

## Control Flow
The header is declarative. Runtime flow is implemented by CGX/RPM source files outside this work item: callers use `mac_ops` callbacks to dispatch hardware-specific behavior while sharing `struct cgx` and `struct lmac` state. Firmware commands serialize through `lmac->cmd_lock`, wait on `wq_cmd_cmplt`, and update `cmd_pend`/`resp` by convention implied by the fields.

## Dependencies
It includes `rvu.h` and `cgx.h`, and relies on kernel wait queues, mutexes, spinlocks, workqueues, list heads, PCI device types, and bitmap/resource structures. It also references mailbox-visible link, FEC, pause, PFC, and event callback structs from included CGX/RVU headers.

## Integration Points
AF handlers for CGX/RPM mailbox messages use these structures to operate on physical ports and expose link state, stats, MAC address filters, pause/PFC, PTP, FEC, and RX/TX controls. NIX/NPC code integrates indirectly by using LMAC mappings and link/channel information to steer packets for CGX-backed PFs.

## Risks
- `mac_ops` function pointers must be fully populated for each supported MAC variant; missing callbacks can lead to null dereferences in feature paths.
- `struct lmac` has multiple synchronization domains: command mutex/waitqueue and callback spinlock. Incorrect lock ordering in implementation files can deadlock or race link events.
- `MAX_LMAC_COUNT` is 8; hardware with more LMACs per MAC would require ABI and bounds changes.
- Several fields represent hardware-specific offsets/counts, so selecting the wrong `mac_ops` for a device can corrupt CSR accesses.

## Test/Build Signals
Build success checks shared type visibility. Runtime signals include CGX/RPM probe, valid LMAC discovery, firmware command completion, link event delivery, stats readout, pause/PFC changes, RX/TX enable/disable, FEC reporting, and correct behavior across CGX and RPM variants.
