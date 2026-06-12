# Research: sources/linux/kernel/power/em_netlink.c

## Purpose
`em_netlink.c` implements generic netlink command handlers and notifications for the Energy Model framework. It lets userspace query performance domains, query performance tables, and subscribe to create/update/delete events.

## Important APIs/Data Structures
- `struct dump_ctx` tracks dump index, start offset, skb, and callback during multipart dumps.
- Query handlers: `dev_energymodel_nl_get_perf_domains_doit()`, `dev_energymodel_nl_get_perf_domains_dumpit()`, and `dev_energymodel_nl_get_perf_table_doit()`.
- Encoding helpers: `__em_nl_get_pd_size()`, `__em_nl_get_pd()`, `__em_nl_get_pd_table_size()`, and `__em_nl_get_pd_table()`.
- Notification APIs: `em_notify_pd_created()`, `em_notify_pd_updated()`, and `em_notify_pd_deleted()`.
- `em_netlink_init()` registers `dev_energymodel_nl_family`.

## Control Flow
A single-domain request validates the ID attribute, looks up the performance domain by ID, computes message size, allocates an skb, writes a generic-netlink reply header, encodes ID/flags/CPU list, and replies. Dump requests iterate all domains from a saved callback index and emit one message per domain. Performance-table requests look up a domain, allocate a reply sized for all performance states, then encode the domain ID and nested state entries under RCU. Notifications first check multicast listeners, build table or delete messages, and multicast to the event group.

## Dependencies
- `linux/energy_model.h` provides `struct em_perf_domain`, `struct em_perf_state`, CPU masks, and table accessors.
- Generic netlink and netlink attribute helpers provide message allocation, policies, replies, dumps, and multicast.
- `uapi/linux/dev_energymodel.h` defines command and attribute IDs.
- `em_netlink.h` provides core Energy Model list/lookup and notification declarations; `em_netlink_autogen.h` provides the family object.

## Integration Points
- `energy_model.c` calls notification helpers after domain creation, update, and deletion.
- `em_netlink_autogen.c` binds these handlers to generated generic-netlink operations.
- Userspace YNL/generated clients can query the `dev_energymodel` family.

## Risks
- Message-size accounting must match actual nested attributes; undersizing returns `-EMSGSIZE`.
- Dump state uses `cb->args[0]` as start but this function does not update it in the shown code, so multipart continuation behavior deserves review.
- Performance table encoding reads the RCU-protected EM table; callers must not hold locks that conflict with EM update paths.

## Test/Build Signals
- Build requires `CONFIG_ENERGY_MODEL=y` and `CONFIG_NET=y` through the Makefile.
- Netlink tests should query an existing PD by ID, dump all PDs, query performance tables, and observe create/update/delete multicast events.
- Error tests should cover missing ID attributes, unknown IDs, allocation failure, and deliberate small-buffer `-EMSGSIZE` paths.
