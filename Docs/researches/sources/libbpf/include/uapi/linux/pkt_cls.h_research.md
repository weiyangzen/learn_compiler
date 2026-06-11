# Research: sources/libbpf/include/uapi/linux/pkt_cls.h

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/include/uapi/linux/pkt_cls.h`
Purpose: traffic-control classifier/action UAPI definitions. It covers action attribute enums, generic action opcodes, policing structs, classifier flags, and schemas for u32, route, fw, flow, basic, cgroup, BPF, flower, matchall, and ematch classifiers.

Important symbols/configuration: action enums `TCA_ACT_*`, action flags `TCA_ACT_FLAGS_*`, action results `TC_ACT_*` including extended opcodes `TC_ACT_JUMP` and `TC_ACT_GOTO_CHAIN`, classifier flags `TCA_CLS_FLAGS_*`, `struct tc_police`, `struct tcf_t`, `struct tc_cnt`, `struct tc_u32_sel`, `struct tc_u32_mark`, `TCA_BPF_*`, large `TCA_FLOWER_*` attribute space, and ematch structures `tcf_ematch_tree_hdr` / `tcf_ematch_hdr`.

Dependencies/integration: depends on `<linux/types.h>` and `<linux/pkt_sched.h>`. It is paired with `pkt_sched.h` for `tc` netlink payload construction.

Risks/study notes: this is another schema-heavy ABI header where enum numbers matter. `struct tc_u32_sel` uses `__struct_group`, so it depends on the compatibility macro contract from `linux/stddef.h`. The flower classifier section is especially broad and likely most relevant for offload-aware BPF/tc integration.
