# Research: sources/linux/drivers/soc/qcom/smem_state.c

## Purpose
`smem_state.c` provides a small registry and consumer API for Qualcomm SMEM state providers. It lets provider drivers register a state object identified by an OF node and lets consumers acquire that state by phandle, then update masked bits through provider-defined operations.

## Important APIs/Data Structures
`struct qcom_smem_state` contains a `kref`, orphan flag, global list node, OF node reference, provider-private pointer, and copied `struct qcom_smem_state_ops`. The global `smem_states` list is protected by `list_lock`.

Exported APIs are `qcom_smem_state_update_bits()`, `qcom_smem_state_get()`, `qcom_smem_state_put()`, `devm_qcom_smem_state_get()`, `qcom_smem_state_register()`, and `qcom_smem_state_unregister()`.

## Control Flow
A provider calls `qcom_smem_state_register()` with its OF node, ops, and private data. The state is allocated, refcounted, added to the global list, and holds an OF node reference. A consumer calls `qcom_smem_state_get()` with an optional connection name; the function maps the name to an index in `"qcom,smem-state-names"`, parses the corresponding `"qcom,smem-states"` phandle and one argument, finds the registered state by node, returns it with an incremented refcount, and reports the bit argument to the caller.

Consumers call `qcom_smem_state_update_bits()` to delegate masked updates to the provider. `qcom_smem_state_unregister()` marks the state orphaned and drops the provider reference; final release removes it from the list, drops the OF node, and frees memory.

## Dependencies
The file depends on OF phandle parsing, device resources, lists, mutexes, krefs, and the public `linux/soc/qcom/smem_state.h` API. `smp2p.c` is a provider in the listed set, registering outbound SMP2P entries as SMEM states.

## Integration Points
Device tree links consumers to providers through `"qcom,smem-states"` and `"qcom,smem-state-names"`. Providers such as SMP2P implement the actual `update_bits` operation. Devres support lets client drivers avoid manual put calls.

## Risks
`qcom_smem_state_update_bits()` checks `orphan` without taking `list_lock`, so provider teardown and consumer updates depend on lifetime/refcount discipline. Missing names, malformed phandle args, or unregistered providers return errors or `-EPROBE_DEFER`. Providers must ensure their private data remains valid until the state is fully released. An unsupported provider operation returns `-ENOTSUPP`.

## Test/Build Signals
The file exports only helper symbols and has no probe/module driver. Build coverage requires SMEM state public headers and OF support. Runtime validation is indirect through consumers successfully acquiring states and providers observing `update_bits` calls. SMP2P outbound entries provide a concrete provider path in this file set.
