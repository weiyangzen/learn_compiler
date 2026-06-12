# Research: sources/linux/drivers/nvmem/apple-efuses.c

## Purpose
This file implements a read-only NVMEM provider for Apple SoC memory-mapped eFuses.

## Important APIs/data structures
`struct apple_efuses_priv` stores the ioremapped fuse base. `apple_efuses_read()` reads 32-bit words with `readl_relaxed()`. Probe builds an `nvmem_config` named `apple_efuses_nvmem`, marked read-only, root-only, 32-bit stride/word size, auto-id, and enabled for legacy fixed OF cells.

## Control flow
Probe allocates private state, maps the first platform resource, sets `config.priv` and size from the resource, and calls `devm_nvmem_register()`. Reads loop over the requested byte count in 32-bit increments, advancing the MMIO offset and destination word pointer.

## Dependencies
The driver depends on platform devices, OF matching, MMIO helpers, and the NVMEM provider API. Kconfig allows it on Apple architecture or compile-test builds.

## Integration points
It binds to `apple,efuses`. Device-tree child cells can be parsed through legacy fixed OF cell support. Consumers and sysfs read from the registered NVMEM device, but only root can read via sysfs because `root_only` is set.

## Risks
The read routine handles only full words, relying on NVMEM core alignment. The provider is read-only and does not validate semantic fuse contents. Incorrect resource sizing would expose the wrong amount of eFuse memory.

## Test/build signals
Build signals require `CONFIG_NVMEM_APPLE_EFUSES`. Runtime validation is a successful platform probe, an NVMEM device named with `apple_efuses_nvmem`, expected resource size, and correct fixed-cell reads such as calibration cells.
