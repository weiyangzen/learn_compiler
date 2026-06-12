# Research: sources/linux/drivers/mmc/core/pwrseq.h

## Purpose
`pwrseq.h` defines the internal MMC power-sequence provider interface and host-side helper declarations. It also provides no-op stubs when OF-based power sequencing is unavailable.

## Important APIs and Data Structures
- `struct mmc_pwrseq_ops` defines optional callbacks: `pre_power_on`, `post_power_on`, `power_off`, and `reset`.
- `struct mmc_pwrseq` stores callbacks, provider device, registry list node, and owning module.
- Public helper declarations cover provider register/unregister, host allocation/free, and hook dispatch.
- Non-`CONFIG_OF` builds return `-ENOSYS` for provider registration and no-op host hooks.

## Control Flow
- The header itself has no dynamic control flow except inline stubs.
- With `CONFIG_OF`, callers link to `pwrseq.c`; without it, host code can call the same helpers and receive harmless no-op behavior.

## Dependencies
- Includes `<linux/types.h>` and forward-declares `struct mmc_host`, `struct device`, and `struct module`.
- Uses `struct list_head` in `struct mmc_pwrseq`, so including compilation units must have list definitions available through their broader include set.

## Integration Points
- Implemented by provider modules such as eMMC reset, SD8787/WILC1000, and simple clock/reset/GPIO sequencing.
- Called by host/core power paths and reset recovery code.
- Provider modules use `owner = THIS_MODULE` so `pwrseq.c` can manage module lifetime.

## Risks
- The callback contract is synchronous and host-context-sensitive; provider callbacks may sleep only when the caller context permits it.
- Stub behavior can hide missing OF support at compile time, so platforms relying on power sequencing must ensure `CONFIG_OF`.
- Missing list header assumptions can surface if include dependencies are refactored.

## Test and Build Signals
- Build signals include successful compilation in both `CONFIG_OF=y` and `CONFIG_OF=n` configurations.
- Runtime validation is indirect: host power-up/reset succeeds only when provider hooks run in the expected order.
