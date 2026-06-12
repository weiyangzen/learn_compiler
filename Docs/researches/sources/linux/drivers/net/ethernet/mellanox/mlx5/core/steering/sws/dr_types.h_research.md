# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_types.h

## Purpose
`dr_types.h` is the central private type and function contract for mlx5 software steering. It defines the object model for domains, tables, matchers, rules, STEs, ICM memory, actions, send rings, command wrappers, match parameters, capabilities, and helper macros used by the direct-rule implementation.

## Important APIs and Data Structures
- Core object structs include `mlx5dr_domain`, `mlx5dr_table`, `mlx5dr_matcher`, `mlx5dr_rule`, `mlx5dr_action`, `mlx5dr_ste`, `mlx5dr_ste_htbl`, and `mlx5dr_icm_chunk`.
- `struct mlx5dr_ste_ctx` is the hardware-format dispatch table for match builders, STE accessors, action encoders, modify-header conversion, chunk allocation, and postsend preparation.
- Match data is represented by `mlx5dr_match_param` and its substructures: `match_spec`, `match_misc`, `match_misc2`, `match_misc3`, `match_misc4`, and `match_misc5`.
- Action data structures cover rewrite/modify-header, reformat, sampler, destination table/vport, range, counter, ASO flow meter, push VLAN, flow tag, and rule action members.
- Capability structures include `mlx5dr_cmd_caps`, `mlx5dr_esw_caps`, vport caps, RoCE caps, and domain RX/TX info.
- Inline helpers implement flex-parser ID classification, ICM chunk sizing, domain/table/STE refcounting, locking, pool type selection, and support checks.
- The header declares command, ICM pool, send ring, buddy allocator, domain, STE, pattern, and argument-manager functions implemented elsewhere.

## Control Flow
This header has little executable control flow beyond inline helpers, but it determines runtime ownership and dispatch. Domains hold per-direction NIC state and global resources. Tables own anchor hash tables. Matchers own STE chains. Rules own RX/TX rule instances. Actions hold refcounts and action-specific payloads. The common code selects a `mlx5dr_ste_ctx` based on steering format and uses its callbacks to build STEs. Locks in `mlx5dr_domain_lock()` and `mlx5dr_domain_nic_lock()` serialize mutations of shared steering structures.

## Dependencies
The header includes Linux vport and refcount headers, flow-steering core definitions, work queue definitions, mlx5 library helpers, direct-rule IFC bitfields, the public `mlx5dr.h`, and debug interfaces. It depends on many mlx5 firmware command and bitfield macros from included headers.

## Integration Points
Every file in the software-steering subsystem relies on this header. It bridges the public `mlx5dr.h` API, fs_dr flow-steering adapter, hardware command wrappers, ICM memory management, send posting, STE format implementations, matcher/rule/action code, debug code, and firmware-owned table compatibility. The `mlx5dr_is_fw_table()` helper is used by fs_dr to route terminal tables to firmware flow-steering commands.

## Risks
Because this header is the shared object model, field changes have broad blast radius. Refcounting and lock helper misuse can create leaks, use-after-free, or races in rule/table/domain mutation. Hardware limits such as `DR_RULE_MAX_STES`, `DR_ACTION_MAX_STES`, parser counts, action cache-line size, and chunk sizes must match implementation assumptions. Match structures mirror device match parameters; layout or semantic drift can produce wrong rules while still compiling.

## Test and Build Signals
Build signal is strong because almost all steering files include this header. Runtime validation should cover domain create/destroy, table/matcher/rule/action lifecycles, STE hash-table allocation, send-ring posting, modify-header patterns/arguments, firmware table interop, and supported/unsupported capability checks. Static analysis should focus on refcount and lock pairing around objects defined here.
