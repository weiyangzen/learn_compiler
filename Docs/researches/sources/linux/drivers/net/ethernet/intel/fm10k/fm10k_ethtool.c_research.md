# Research: sources/linux/drivers/net/ethernet/intel/fm10k/fm10k_ethtool.c

## Purpose
`fm10k_ethtool.c` provides the fm10k ethtool surface: statistics strings/values, register dumps, driver info, pause settings, message level, ring sizing, interrupt coalescing, RSS hash fields, RSS indirection/key management, mailbox self-test, private flags, channel counts, and timestamp info.

## Important APIs and Data Structures
- `struct fm10k_stats` describes statistic names, member sizes, and offsets for generic stat extraction.
- Static stat arrays cover netdev, global interface, PF-only, mailbox, and per-queue stats.
- Ring and coalesce callbacks include `fm10k_get_ringparam()`, `fm10k_set_ringparam()`, `fm10k_get_coalesce()`, and `fm10k_set_coalesce()`.
- RSS callbacks include `fm10k_get_rssh_fields()`, `fm10k_set_rssh_fields()`, `fm10k_write_reta()`, `fm10k_get_rssh()`, and `fm10k_set_rssh()`.
- `fm10k_set_ethtool_ops()` installs the static `fm10k_ethtool_ops`.

## Control Flow
Stats string/count paths compose static stats plus PF-only stats and per-queue stats based on `hw->mac.max_queues`. Stats retrieval first calls `fm10k_update_stats()`, then extracts typed fields by offset, writing zeroes for absent rings.

Register dumping selects PF or VF layouts, then dumps general registers, VSI/RSS registers, queue registers, and interrupt throttling registers. Ring resizing clamps and aligns descriptor counts; if the interface is down it updates counts in place, otherwise it sets the reset bit, allocates temporary rings, brings the device down, prepares new resources before freeing old resources, copies successful rings back, brings the device up, and clears reset state.

Coalescing stores fixed or adaptive ITR values in the interface and all q_vectors. RSS field setters validate supported hash combinations, toggle UDP RSS flags, warn about fragmented UDP ordering when enabling UDP RSS, and rewrite MRQC. RETA/key setters validate indirection entries against current RSS queue count and write changed hardware registers. Channel changes validate combined-only channels and call `fm10k_setup_tc()` to rebuild mappings.

## Dependencies
- Includes `<linux/ethtool.h>`, `<linux/vmalloc.h>`, and `fm10k.h`.
- Uses netdev stats, ethtool ops, vmalloc/vfree, PCI names, mailbox TLV test helpers, fm10k register access, ring resource setup/free functions, reset/up/down paths, and TC setup.
- Depends on PF/VF hardware constants for register dump sizing and RSS register layout.

## Integration Points
- Netdev setup calls `fm10k_set_ethtool_ops()`.
- `fm10k_update_stats()`, queue resource management, reset, NAPI/ring state, and TC setup are coordinated through ethtool operations.
- User space reaches this file through `ethtool -S`, `-d`, `-g`, `-G`, `-c`, `-C`, `-n`, `-N`, `-x`, `-X`, `-l`, `-L`, and self-test commands.

## Risks
- Ring resizing has a broad blast radius: resource allocation, down/up sequencing, reset state, and copying ring structs must stay consistent.
- Register dump length constants must match the exact dump logic; otherwise ethtool can overrun or truncate output.
- UDP RSS can reorder fragmented packets; the code warns but still allows it.
- Stat extraction by offset and size is compact but type-sensitive; unsupported member sizes trigger warnings and zero output.
- Channel changes interact with DCB traffic classes and RSS limits.

## Test and Build Signals
- Build with fm10k enabled validates ethtool ops signatures against the kernel version.
- Runtime signals include stable `ethtool -S`, correct PF/VF register dump sizes, successful ring resize while up and down, coalesce changes reflected in q_vectors, RSS key/indirection updates, mailbox self-test on VFs, and channel changes that preserve traffic.
