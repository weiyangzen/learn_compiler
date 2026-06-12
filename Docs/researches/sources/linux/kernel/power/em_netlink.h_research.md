# Research: sources/linux/kernel/power/em_netlink.h

## Purpose
`em_netlink.h` declares the Energy Model core hooks used by the netlink implementation and provides stubs when Energy Model netlink support is not compiled.

## Important APIs/Data Structures
- `for_each_em_perf_domain()` iterates registered Energy Model performance domains.
- `em_perf_domain_get_by_id()` resolves a performance domain by integer ID.
- `em_notify_pd_created()`, `em_notify_pd_deleted()`, and `em_notify_pd_updated()` emit lifecycle notifications.
- Stub definitions return `-EINVAL`, `NULL`, or no-op when `CONFIG_ENERGY_MODEL` and `CONFIG_NET` are not both enabled.

## Control Flow
The header uses preprocessor configuration to expose real function declarations only for net-enabled Energy Model builds. Otherwise, inline stubs let `energy_model.c` call notification helpers without scattering `#ifdef CONFIG_NET` checks through the core code.

## Dependencies
- `struct em_perf_domain` is declared by Energy Model headers included by users of this header.
- Configuration symbols `CONFIG_ENERGY_MODEL` and `CONFIG_NET` select real netlink support.

## Integration Points
- `energy_model.c` includes this header to notify netlink listeners and to define the real iterator/lookup functions under the same config.
- `em_netlink.c` includes it to call the core list iterator and ID lookup.
- The Makefile includes `em_netlink.o` only when `CONFIG_NET` is enabled.

## Risks
- Stubbed `for_each_em_perf_domain()` returns `-EINVAL`; callers need to treat that as "feature unavailable" outside net-enabled builds.
- This header intentionally hides netlink absence from the core Energy Model, so tests must verify both real and stub paths.

## Test/Build Signals
- Build should cover `CONFIG_ENERGY_MODEL=y, CONFIG_NET=n` and ensure core Energy Model links via stubs.
- Net-enabled builds should resolve real functions from `energy_model.c`/`em_netlink.c`.
- Runtime signal for stub builds is absence of the generic-netlink family and no emitted notifications.
