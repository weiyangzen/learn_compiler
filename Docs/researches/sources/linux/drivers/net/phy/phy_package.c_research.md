# Research: sources/linux/drivers/net/phy/phy_package.c

## Purpose
`phy_package.c` provides shared state for multi-PHY packages, such as quad PHY transceivers, and helpers for package-relative register access. It lets several `struct phy_device` instances share a base address, optional device-tree package node, one-time initialization flags, and driver-private storage.

## Important APIs/Data Structures
- `struct phy_package_shared`: package base address, optional package DT node, refcount, flags, private data size, and shared private pointer.
- `phydev->shared`: pointer from each member PHY to the shared package structure.
- Accessors: `phy_package_get_node()` and `phy_package_get_priv()`.
- Register helpers: `__phy_package_read()`, `__phy_package_write()`, `__phy_package_read_mmd()`, and `__phy_package_write_mmd()`.
- Membership APIs: `phy_package_join()`, `of_phy_package_join()`, `phy_package_leave()`, `devm_phy_package_join()`, and `devm_of_phy_package_join()`.
- One-shot helpers: `phy_package_init_once()` and `phy_package_probe_once()`.

## Control Flow
`phy_package_join()` validates the base address, locks the MDIO bus `shared_lock`, and looks up `bus->shared[base_addr]`. The first member allocates `phy_package_shared`, optional private data, initializes the base address and refcount, and stores it in the bus array. Later members validate compatible `priv_size`, increment the refcount, and share the same structure. The caller's `phydev->shared` is set after unlocking.

`of_phy_package_join()` finds the PHY node parent, requires it to be named `ethernet-phy-package`, reads its `reg` property as the package base address, joins the package, and stores the package node in `shared->np`.

Package-relative C22 helpers add an address offset to `shared->base_addr` and call unlocked MDIO read/write operations. MMD helpers validate register/devad bounds and route through `mmd_phy_read()`/`mmd_phy_write()` using the package member's C22/C45 mode.

`phy_package_leave()` drops the package node reference if present, decrements the refcount, removes and frees the shared object and private data when the last member leaves, and clears `phydev->shared`.

## Dependencies
- MDIO bus shared storage and lock in `struct mii_bus`.
- Device-tree node APIs for package discovery.
- Local `phylib.h` for declarations and `phylib-internal.h` for MDIO/MMD helper visibility.
- `mmd_phy_read()` and `mmd_phy_write()` from `phy-core.c`.

## Integration Points
- Multi-port PHY drivers call join helpers during probe/config init and use shared private storage for package-wide state.
- `devm_*` variants integrate with driver-managed resources and automatically leave on device detach.
- Package-relative register helpers let a member PHY access global package registers by offset from the shared base address.
- `phy_package_init_once()` and `phy_package_probe_once()` coordinate package-wide initialization among per-PHY probe calls.

## Risks
- Shared private data has no built-in locking beyond allocation/refcounting; drivers must serialize accesses themselves.
- `of_phy_package_join()` stores the same package node pointer in shared state; leave paths call `of_node_put()` for members with `shared->np`, so DT refcount expectations must remain balanced.
- All package MMD helpers assume the entire package is either C22 or C45; mixed packages are not represented.
- Joining with the same base address and different private sizes fails, so all package members must agree exactly.

## Test/Build Signals
- Build coverage should include OF and non-OF package joins plus devres-managed variants.
- Runtime signals are mostly error returns from invalid base addresses, incompatible private sizes, invalid package node names, and out-of-range address offsets.
- Useful tests cover first and repeated joins, one-shot flag behavior, package-relative C22 and MMD access, DT package parsing, managed cleanup, and last-member free.
