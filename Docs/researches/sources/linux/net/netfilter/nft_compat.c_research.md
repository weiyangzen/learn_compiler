# Research: sources/linux/net/netfilter/nft_compat.c

## Purpose
`nft_compat.c` adapts legacy x_tables matches and targets so they can be used as nf_tables expressions named `match` and `target`. It also exposes an nfnetlink compatibility query path that lets userspace discover or request legacy xt extension revisions.

## Important APIs/data structures
Key structures include `nft_xt_match_priv`, `union nft_entry`, dynamically allocated `struct nft_expr_ops`, `struct xt_action_param`, `struct xt_mtchk_param`, and `struct xt_tgchk_param`. Important entry points are `nft_match_select_ops()`, `nft_target_select_ops()`, `nft_match_eval()`, `nft_match_large_eval()`, `nft_target_eval_xt()`, `nft_target_eval_bridge()`, and `nfnl_compat_get_rcu()`. Large match private data is externalized once `NFT_EXPR_SIZE(XT_ALIGN(matchsize))` exceeds `NFT_MATCH_LARGE_THRESH`.

## Control flow
Userspace supplies match/target name, revision, and opaque info. The select path requests the xt module, validates info size, allocates an expression ops object, chooses bridge or normal target evaluation, and records the xt extension in `ops->data`. Init copies and aligns user info, parses optional `NFTA_RULE_COMPAT`, waits for pending xt destructors, builds xt check parameters, and calls `xt_check_match()` or `xt_check_target()`. Evaluation builds `xt_action_param`, invokes legacy xt callbacks, and converts xt/ebtables results into nft verdicts. Destroy calls legacy destructors, drops module references, and frees dynamic ops.

## Dependencies
The file depends on nf_tables core registration, nfnetlink, x_tables, iptables, ip6tables, ebtables, arptables, and nf_log module request support. It uses nft chain hook/type validation helpers and module reference accounting around xt extensions.

## Integration points
It registers `match` and `target` expression types and the `NFNL_SUBSYS_NFT_COMPAT` subsystem. It bridges nft rule attributes to xt check/eval/destroy contracts and supports LOG/NFLOG module autoloading during target init.

## Risks
Opaque xt info sizing, alignment, and usersize handling must remain exact or legacy modules can see malformed private data. Dynamic ops lifetime is sensitive because module references and `kfree(expr->ops)` are paired in several paths. Hook and table dependency validation protects legacy nat-only assumptions. Bridge verdict translation is special and can diverge from normal xt verdict semantics.

## Test/build signals
Build coverage needs families `NFPROTO_IPV4`, `NFPROTO_IPV6`, `NFPROTO_BRIDGE`, and `NFPROTO_ARP` with x_tables enabled. Runtime signals include successful `nft` rules using xt matches/targets, nfnetlink compatibility GET replies, module autoload for LOG/NFLOG, and teardown without leaked module references or delayed destructor races.
