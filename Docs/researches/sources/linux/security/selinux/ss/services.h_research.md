# Research: sources/linux/security/selinux/ss/services.h

## Purpose

`services.h` exposes the small internal interface shared by SELinux service code, sidtab conversion, and extended-permission handling. It defines the active policy wrapper and policy class/permission mapping records.

## Important APIs/Data Structures

- `struct selinux_mapping` maps one kernel security class to a policy class value and maps kernel permission indexes to policy permission bits.
- `struct selinux_map` owns the mapping array and its size.
- `struct selinux_policy` combines the policy SID table, `policydb`, class map, and latest granting sequence number published through RCU.
- `struct convert_context_args` carries old and new policydb pointers for context conversion during policy reload.
- Declared helpers: `services_compute_xperms_drivers()`, `services_compute_xperms_decision()`, and `services_convert_context()`.

## Control Flow

During policy load, services code builds a `selinux_map` from kernel class mappings and the loaded `policydb`. During reload, `sidtab_convert()` receives `convert_context_args` so each old context can be translated into the new policy representation. Extended-permission computation helpers are invoked while walking avtab nodes for ioctl/netlink-style permissions.

## Dependencies

The header includes `policydb.h`, which brings in SID table, avtab, context, MLS, and ebitmap definitions. It depends on SELinux access-vector structures such as `extended_perms`, `extended_perms_decision`, and `avtab_node`.

## Integration Points

`services.c` defines and consumes the structures for policy lifecycle and decision computation. `sidtab.c` uses `services_convert_context()` and `sidtab_convert_params` to live-convert SID entries while a new policy is being prepared. Other SELinux code sees `struct selinux_policy` through the global `selinux_state.policy` RCU pointer.

## Risks

`struct selinux_policy` is the RCU-published unit; lifetime and member ownership must remain consistent with `selinux_policy_free()`. Class/permission mapping entries use class zero as a null slot and assume bounds checks before indexing. Context conversion arguments must refer to policies that remain alive through sidtab conversion.

## Test/Build Signals

Successful builds should cover policy reloads and extended permissions. Runtime signals include correct class/permission translation, stable AVC sequence numbers through `latest_granting`, successful sidtab conversion on reload, and correct ioctl/netlink extended-permission decisions.
