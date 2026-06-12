# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_impl.c

## Purpose

This file is the Sparx5 platform glue for the common Microchip VCAP API. It maps Sparx5 VCAP instances to chain IDs and hardware address ranges, initializes hardware blocks, configures per-port key selection, validates rule keysets against current port configuration, injects default port/lookup keys, and implements register-level cache read/write/update/move callbacks for IS0, IS2, ES0, and ES2.

## Important APIs/data structures

- `const struct sparx5_vcap_inst sparx5_vcap_inst_cfg[]` describes seven logical instances: three IS0/CLM instances, two IS2 instances, one ES0, and one ES2.
- `int sparx5_vcap_init(struct sparx5 *sparx5)` allocates `struct vcap_control`, creates one `struct vcap_admin` per instance, maps hardware blocks, initializes address ranges, enables key selection, and creates debugfs entries.
- `void sparx5_vcap_deinit(struct sparx5 *sparx5)` disables lookup selection, deletes rules, frees admins, and frees the control object.
- `int sparx5_vcap_get_port_keyset(...)`, `void sparx5_vcap_set_port_keyset(...)`, and `bool sparx5_vcap_is_known_etype(...)` are the external helper API declared in the header.
- `static const struct vcap_operations sparx5_vcap_ops` connects the common VCAP API to Sparx5 callbacks: keyset validation, default-field insertion, cache erase/read/write, range init, update, move, and port info.
- The cache helpers use `admin->cache.keystream`, `maskstream`, `actionstream`, `counter`, and `sticky` as staging buffers before hardware update commands.

## Control flow

Initialization allocates `vcap_control`, selects the generated Sparx5 model through `ctrl->vcaps` and `ctrl->stats`, installs `sparx5_vcap_ops`, and iterates instance configuration. Each instance allocates an admin and cache streams, maps Super VCAP or ES cores, initializes the valid address range, optionally enables per-port key selection for the first instance of a VCAP type, then joins the control list. Debugfs directories are created after instance setup.

Rule programming flows through the common VCAP API into callbacks. `validate_keyset` reads the active port selector registers for the rule chain/protocol, compares them with candidate keysets, and returns a matching keyset or `-ENOENT`. `add_default_fields` injects ingress/egress port constraints and `LOOKUP_FIRST_IS` keys where appropriate. Cache-write callbacks copy encoded key/action/counter streams into the relevant VCAP cache registers, `update` issues hardware read/write/init commands, and `move` issues hardware move-up/move-down commands.

Port key selection uses defaults during init and can be changed later through `sparx5_vcap_set_port_keyset()`. IS0 maps selected keysets to Ethernet/IP selector fields in `ANA_CL_ADV_CL_CFG`. IS2 maps ARP/IPv4/IPv6/non-Ethernet selectors in `ANA_ACL_VCAP_S2_KEY_SEL`. ES2 maps ARP/IPv4/IPv6 selectors in `EACL_VCAP_ES2_KEY_SEL`. ES0 is effectively forced to ISDX lookup mode.

## Dependencies

- Includes common VCAP debugfs/API headers and Sparx5 headers: `vcap_api_debugfs.h`, `sparx5_main_regs.h`, `sparx5_main.h`, `sparx5_vcap_impl.h`, `sparx5_vcap_ag_api.h`, and `sparx5_vcap_debugfs.h`.
- Uses generated register macros for Super VCAP, ES0, ES2, ANA ACL/CL, REW, EACL, and XQS blocks.
- Depends on common VCAP helpers such as `vcap_rule_add_key_u32`, `vcap_rule_add_key_u72`, `vcap_rule_add_key_bit`, `vcap_lookup_keyfield`, `vcap_keyset_list_add`, `vcap_keyset_name`, `vcap_debugfs`, `vcap_port_debugfs`, and `vcap_del_rules`.
- Uses Linux allocation, list, mutex, bitmap/bit, and polling primitives.

## Integration points

- The Sparx5 main driver calls `sparx5_vcap_init()` and `sparx5_vcap_deinit()` as part of device lifetime.
- TC flower/VCAP client code relies on this file through `sparx5->vcap_ctrl` and the common VCAP operations.
- `sparx5_vcap_debugfs.c` is wired through `.port_info`.
- `sparx5_vcap_ag_api.c` supplies the model tables used by `ctrl->vcaps` and `ctrl->stats`.
- Per-port keyset helpers coordinate with TC rule installation so the hardware parser selects key formats compatible with requested rules.
- ES0 counter handling integrates with XQS queue statistics and uses `sparx5->queue_stats_lock`.

## Risks

- Hardware register programming is highly VCAP-type-specific. Incorrect dispatch, address range, or selector mapping can corrupt unrelated VCAP entries or make rules impossible to hit.
- `sparx5_vcap_block_init()` passes `last_valid_addr - first_valid_addr` as count, while `_sparx5_vcap_range_init()` treats count as `size = count - 1`; this relies on surrounding conventions and is sensitive to off-by-one changes.
- Polling functions ignore timeout return values, so failed hardware update completion is not propagated.
- IS2 keyset-to-selector helpers can return `VCAP_KFS_NO_VALUE` for unsupported mappings, which is a keyset enum value being written as a selector value; callers depend on validation to prevent bad combinations.
- Default-field insertion logs but does not fail when an ingress port mask cannot be added, which may leave a broader-than-intended rule if upstream does not catch the missing key.
- ES0 counter reads can overwrite the VCAP counter with XQS ESDX counter data only when nonzero, so counter semantics differ from IS0/IS2/ES2.
- Init error paths return immediately on admin allocation failure without freeing already allocated admins/control in the visible code.

## Test/build signals

- Build requires `CONFIG_VCAP` and Sparx5 register definitions to remain in sync with macro names used here.
- Common VCAP KUnit tests exercise generic model/API behavior, while this file needs Sparx5-specific runtime testing for register programming.
- Functional signals include successful VCAP debugfs creation, TC rule add/delete/dump, hit counters, rule movement when priorities change, and correct per-port matching for IS0/IS2/ES0/ES2.
- Keyset validation can be tested by requesting rules for ARP, IPv4, IPv6, MAC/ETYPE, IP_7TUPLE, and ES0 ISDX and checking that unsupported combinations are rejected.
- Deinit paths should be exercised by driver unload/unbind to catch stale rules, missed lookup disablement, and memory leaks.
