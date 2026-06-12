# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/oproxy.c

## Purpose
Implements an object proxy that wraps another NVKM object while allowing pre/post hooks around lifecycle and delegation.

## Important APIs/data structures
Exports `nvkm_oproxy_ctor()` and `nvkm_oproxy_new_()`. Uses `struct nvkm_oproxy`, `struct nvkm_oproxy_func`, proxied `struct nvkm_object`, and a proxy object function table.

## Control flow
Most operations delegate to the wrapped object's corresponding callback. Init/fini/dtor can run hook arrays before and after the proxied operation. Destructor drops the proxied object with `nvkm_object_del()`. Class and event queries adjust the parent before delegation.

## Dependencies
Depends on NVKM object lifecycle and callback contracts.

## Integration points
Used when an exposed object needs extra setup/teardown or policy while retaining most behavior from an underlying object.

## Risks
Hook ordering affects hardware state. Delegated callbacks may be absent, returning `-ENODEV`/`-ENOSYS`. Dtor ownership of the wrapped object must be clear to avoid double free.

## Test/build signals
Tests should cover proxy delegation, hook failure behavior during suspend, child class lookup, uevent forwarding, and destructor ownership.
