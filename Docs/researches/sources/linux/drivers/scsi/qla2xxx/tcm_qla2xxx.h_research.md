# Research: sources/linux/drivers/scsi/qla2xxx/tcm_qla2xxx.h

## Purpose
This header defines private data structures for the qla2xxx target-core fabric implementation. It models NodeACLs, target portal groups, per-lport lookup tables, and target lport state used by `tcm_qla2xxx.c`.

## Important APIs/data structures
`TCM_QLA2XXX_NAMELEN` fixes formatted WWN storage length, and `TCM_QLA2XXX_DEFAULT_TAGS` provides a fallback per-session tag count. `tcm_qla2xxx_nacl` embeds `se_node_acl` and stores initiator WWNN, formatted name, current `fc_port`, and `se_session`. `tcm_qla2xxx_tpg_attrib` stores configfs policy flags. `tcm_qla2xxx_tpg` embeds `se_portal_group`. `tcm_qla2xxx_lport` embeds `se_wwn`, qla target state, S_ID btree, loop-id map, WWPN/NPIV names, and the bound `scsi_qla_host`.

## Control flow
The header has no executable control flow. The structures are allocated and wired during configfs lport/TPG creation, filled during session setup, consulted on ATIO/TMR lookup, and cleared during session/lport teardown.

## Dependencies
It depends on target-core base types, Linux btree support, and qla2xxx target definitions from `qla_target.h`. It also relies on qla core types such as `fc_port`, `scsi_qla_host`, and `qla_tgt` being available through included qla headers.

## Integration points
`tcm_qla2xxx.c` uses these structures in configfs callbacks and qla target callbacks. The lport maps connect qla low-level session identifiers to target-core ACLs. The embedded `qla_tgt` and `se_wwn` members let the same object participate in both qla2xxx target-mode state and target-core fabric registration.

## Risks
The S_ID btree and loop-id array must be updated under the qla target session lock or stale session pointers can be observed from IRQ/workqueue paths. The loop-id map is sized for all 16-bit loop IDs and must be freed on every lport error path. Formatted WWN buffers depend on strict length assumptions shared with parser/formatter code.

## Test/build signals
Build signals are clean compilation of `tcm_qla2xxx.c` and target-core callbacks. Runtime signals include successful lport allocation, loop-id map allocation, btree initialization/destruction, NodeACL creation from strict WWN names, and correct session lookup by both S_ID and loop ID.
