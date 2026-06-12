# Research: sources/linux/net/ipv4/netfilter/arpt_mangle.c

## Purpose
Defines the legacy/nft-compat ARP `mangle` xtables target, allowing rule actions to rewrite ARP sender/target hardware and protocol addresses in-place and then return a configured verdict.

## Important APIs/Data Structures
Registers `struct xt_target arpt_mangle_reg` with name `"mangle"`, family `NFPROTO_ARP`, target handler `target`, and checker `checkentry`. The target payload is `struct arpt_mangle`, with flags such as `ARPT_MANGLE_SDEV`, `ARPT_MANGLE_SIP`, `ARPT_MANGLE_TDEV`, `ARPT_MANGLE_TIP`, and verdict `target`.

## Control Flow
The target first ensures the full skb is writable. It walks the ARP payload after `struct arphdr` using header protocol length (`pln`) and hardware length (`hln`), conditionally copies configured source device address, source IP, target device address, and target IP. Target fields are rejected on FireWire devices where the target hardware/protocol layout is special. The check path rejects unknown/empty flags and only permits `NF_DROP`, `NF_ACCEPT`, or `XT_CONTINUE`.

## Dependencies
Depends on ARP netfilter target definitions, x_tables registration, skb writeability helpers, netdevice type checks, and optional `CONFIG_FIREWIRE_NET` behavior.

## Integration Points
Consumed by arptables and nft compatibility ARP rules. It is evaluated by `arp_tables.c` through the x_tables target callback path and built when `CONFIG_IP_NF_ARP_MANGLE` is enabled.

## Risks
The target trusts ARP header lengths after rule matching, so every payload write still bounds-checks against `skb_tail_pointer`. Incorrect length handling can corrupt packets or drop valid traffic. FireWire special cases prevent writing nonexistent target fields. Returning arbitrary verdicts is intentionally blocked by `checkentry`.

## Test/Build Signals
Builds as `arpt_mangle.o`. Runtime tests should rewrite each of the four supported ARP fields, verify malformed/truncated packets drop, validate unsupported verdict rejection, and confirm FireWire target-field rewrites are refused when that config is enabled.
