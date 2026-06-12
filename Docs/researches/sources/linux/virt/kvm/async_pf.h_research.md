# Research: sources/linux/virt/kvm/async_pf.h

## Purpose
Header interface and stubs for common KVM asynchronous page fault support.

## Important APIs/data structures
Declares async PF helpers when enabled and provides no-op macros when the feature is disabled.

Observed top-level signals: `#define __KVM_ASYNC_PF_H__`, `#define kvm_async_pf_init() (0)`, `#define kvm_async_pf_deinit() do {} while (0)`, `#define kvm_async_pf_vcpu_init(C) do {} while (0)`.

## Control flow
Architecture/common KVM code can call the helpers unconditionally while config selects real or stub behavior.

## Dependencies
Depends on KVM async PF config state and types from KVM host headers in including files.

## Integration points
Used by `async_pf.c` and architecture KVM paths that queue/check async page faults.

## Risks
Stub behavior must preserve call-site assumptions when async PF is disabled.

## Test/build signals
Both enabled and disabled KVM async PF builds should compile.
