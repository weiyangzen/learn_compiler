# Research: sources/linux/tools/testing/selftests/kvm/lib/arm64/gic_v3_its.c

## Purpose
This file implements guest-side helpers for configuring and commanding a GICv3 ITS in ARM64 KVM selftests. It initializes ITS tables and command queue state and emits common ITS commands used by MSI/LPI tests.

## Important APIs/data structures
The key structure is `struct its_cmd_block`, a four-word ITS command with native and little-endian views. Public APIs include `its_init()`, `its_send_mapd_cmd()`, `its_send_mapc_cmd()`, `its_send_mapti_cmd()`, `its_send_invall_cmd()`, and `its_send_sync_cmd()`. Helper encoders set command opcode, device ID, event ID, physical interrupt ID, table size, ITT base, valid bit, target redistributor, and collection ID.

## Control flow
Initialization finds BASER registers by type, installs collection and device tables, installs the command queue through `GITS_CBASER`, and enables the ITS. Command senders zero a command block, encode command-specific fields, fix endianness, copy it into the command queue at `GITS_CWRITER`, issue a store barrier, and advance `CWRITER`. A polling loop checks `GITS_CREADR`, but its iteration constant is zero because KVM processes the command synchronously for this selftest use case.

## Dependencies
The file depends on GICv3 ITS register definitions, relaxed MMIO accessors, byte-order helpers, `GENMASK_ULL`, `ilog2`, barriers, and guest assertions. It includes KVM ARM UAPI headers and selftest GIC/VGIC/processor headers.

## Integration points
Host-side `vgic_its_setup()` maps and initializes the ITS device so these guest helpers can access `GITS_BASE_GVA`. LPI setup also integrates with redistributor LPI enablement in `gic_v3.c`.

## Risks
The command queue polling behavior assumes synchronous KVM ITS command processing; a future asynchronous emulator would require nonzero polling or a different wait path. Table sizes must be valid powers/aligned as expected by ITS encoding.

## Test/build signals
Build requires ARM64 GIC ITS definitions. Runtime failures occur through `GUEST_FAIL` if a required BASER type is absent or through assertions if commands are not processed as expected.
