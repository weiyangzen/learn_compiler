# Research: sources/linux/net/core/mp_dmabuf_devmem.h

## Purpose
`mp_dmabuf_devmem.h` declares the page-pool device-memory provider interface for dmabuf-backed netmem and supplies no-op/error inline fallbacks when `CONFIG_NET_DEVMEM` is disabled.

## Important APIs/Data Structures
When `CONFIG_NET_DEVMEM` is enabled, the header declares `mp_dmabuf_devmem_init()`, `mp_dmabuf_devmem_alloc_netmems()`, `mp_dmabuf_devmem_destroy()`, and `mp_dmabuf_devmem_release_page()`. The relevant external types are `struct page_pool` and `netmem_ref`.

When the config is disabled, inline fallbacks return `-EOPNOTSUPP` for init, `0` for allocation, do nothing for destroy, and return `false` for release.

## Control Flow
There is no implementation control flow in this header beyond configuration selection. Callers can compile unconditionally against the API: enabled builds link to real implementations elsewhere, while disabled builds use the inline fallback behavior.

## Dependencies
The header depends on `net/netmem.h` for `netmem_ref` and related declarations. It also depends on the `CONFIG_NET_DEVMEM` build option to choose between external declarations and inline fallback definitions.

## Integration Points
Page-pool and network memory-provider code can call this API to initialize, allocate, destroy, or release dmabuf device-memory backed netmems. The fallback path lets callers retain simple code paths while making device memory support optional at build time.

## Risks
Callers must treat `0` from `mp_dmabuf_devmem_alloc_netmems()` as allocation failure in disabled builds. The fallback `destroy()` is intentionally empty, so callers must not rely on it for generic page-pool cleanup unrelated to devmem. Because the enabled declarations have no definitions in this listed file, ABI or semantic changes must be coordinated with the implementation file and all callers.

## Test/Build Signals
The key build signal is compiling both `CONFIG_NET_DEVMEM=y` and disabled configurations. Disabled configuration tests should verify callers handle `-EOPNOTSUPP`, zero netmem allocation, and `false` release. Enabled tests must link against the real provider implementation and exercise page-pool lifecycle integration.
