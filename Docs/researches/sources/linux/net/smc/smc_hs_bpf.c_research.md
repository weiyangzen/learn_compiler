# Research: sources/linux/net/smc/smc_hs_bpf.c

## Purpose

`smc_hs_bpf.c` adds BPF struct-ops support for SMC handshake control. It lets BPF-provided `struct smc_hs_ctrl` instances register by name and provide callbacks that influence TCP option handling during the SMC handshake path.

## Important APIs/data structures

- Global registry: `smc_hs_ctrl_list` protected by `smc_hs_ctrl_list_lock` and read through RCU.
- `smc_hs_ctrl_reg()` and `smc_hs_ctrl_unreg()` add and remove controllers.
- `smc_hs_ctrl_find_by_name()` performs an RCU list lookup by controller name.
- `__smc_bpf_hs_ctrl` supplies CFI stub callbacks.
- `bpf_smc_hs_ctrl_ops` describes the BPF struct-ops type named `smc_hs_ctrl`.
- `bpf_smc_hs_ctrl_init()` registers the struct-ops type with the BPF subsystem.

## Control flow

At initialization, `bpf_smc_hs_ctrl_init()` calls `register_bpf_struct_ops()`. When a BPF struct-ops object is registered, `smc_bpf_hs_ctrl_reg()` rejects linked mode and then inserts the object into the controller list if no controller with the same name exists. Member initialization validates and copies the name through `bpf_obj_name_cpy()` and accepts only known flags. Unregistration removes the controller from the RCU list and waits for readers with `synchronize_rcu()`.

## Dependencies

The file depends on BPF verifier, BPF core, BTF, RCU list helpers, and `smc_hs_bpf.h`. Callback types and `struct smc_hs_ctrl` come from `<net/smc.h>`.

## Integration points

- Consumers call `smc_hs_ctrl_find_by_name()` under `rcu_read_lock()` to find a named handshake controller.
- Initialization is reached through the SMC module path via the declaration in `smc_hs_bpf.h`.
- The verifier delegates function prototype lookup to `bpf_base_func_proto()` and access validation to `bpf_tracing_btf_ctx_access()`.

## Risks

- Duplicate-name prevention calls the RCU lookup while holding the spinlock; readers must still obey the RCU requirement documented in the header.
- `smc_bpf_hs_ctrl_reg()` rejects non-NULL `bpf_link`, so callers expecting link-based lifetime will get `-EOPNOTSUPP`.
- Only `name` and `flags` are custom initialized; other callback members rely on struct-ops/BTF handling and the CFI stubs.
- Flag validation rejects unknown bits using `SMC_HS_CTRL_ALL_FLAGS`.

## Test/build signals

- Build requires `CONFIG_SMC_HS_CTRL_BPF` and BPF struct-ops infrastructure.
- Registration tests should cover duplicate names, invalid BPF object names, invalid flags, and unregister/read-side RCU safety.
- Runtime tests should confirm lookup succeeds only under the registered name and disappears after unregister.
