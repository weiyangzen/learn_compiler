# Research: sources/linux/include/uapi/linux/netfilter.h

## Purpose
This header defines shared netfilter verdicts, hook numbers, protocol-family constants, queue flags, and logging marks used by netfilter UAPI headers. The leading source comment describes: Responses from hook functions..

## Important APIs/Data Structures
Named enums include `nf_inet_hooks`, `nf_dev_hooks`. The header exports 12 object-like macros and 2 function-like helper macros; dominant macro families are `NF_VERDICT` (5), `NF_ACCEPT` (1), `NF_DROP` (1), `NF_MAX` (1), `NF_QUEUE` (1), `NF_REPEAT` (1), `NF_STOLEN` (1), `NF_STOP` (1). Representative macros: `NF_DROP` = `0`, `NF_ACCEPT` = `1`, `NF_STOLEN` = `2`, `NF_QUEUE` = `3`, `NF_REPEAT` = `4`, `NF_STOP` = `5`, `NF_MAX_VERDICT` = `NF_STOP`, `NF_VERDICT_MASK` = `0x000000ff`, `NF_VERDICT_FLAG_QUEUE_BYPASS` = `0x00008000`, `NF_VERDICT_QMASK` = `0xffff0000`, plus 2 more. Function-like helpers include `NF_QUEUE_NR(x)`, `NF_DROP_ERR(x)`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/types.h>`, `<linux/compiler.h>`, `<linux/in.h>`, `<linux/in6.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/netfilter.h_research.md`; no checklist state is modified.
