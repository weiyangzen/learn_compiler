# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/definer.c

## Purpose
`definer.c` converts match templates into hardware match definers. It maps `fte_match_param` masks to HWS header-layout fields, selects DW/byte definer selectors, creates tag masks and match tags, caches firmware definer objects, and initializes/uninitializes match-template definers.

## Important APIs and Data Structures
- Setter macros `HWS_SET32()` and `HWS_GET32()` write/read bit fields in match tags and handle unaligned fields across dwords.
- `struct mlx5hws_definer_sel_ctrl` tracks allowed and used full-DW, limited-DW, and byte selectors during layout search.
- `struct mlx5hws_definer_conv_data` carries context, field-copy array, and match flags while converting match parameters.
- `hws_definer_fname_to_str[]` maps definer field names to debug strings.
- Conversion functions `hws_definer_conv_outer()`, `hws_definer_conv_inner()`, and `hws_definer_conv_misc*()` translate mask fields into field-copy descriptors and validate unsupported/conflicting combinations.
- `hws_definer_find_best_match_fit()` tries normal match definer selectors first, then jumbo selectors if allowed.
- `mlx5hws_definer_calc_layout()` produces the field-copy array and selector layout for a match template.
- `mlx5hws_definer_create_tag()` builds a runtime match tag from match parameters and field-copy descriptors.
- `mlx5hws_definer_get_obj()` and `mlx5hws_definer_free()` manage a refcounted cache of firmware definer objects.
- `mlx5hws_definer_mt_init()` and `mlx5hws_definer_mt_uninit()` attach/detach a definer to a match template.

## Control Flow
Layout calculation allocates a header-layout buffer, converts enabled match criteria into a full field-copy array, validates match flag conflicts, compresses active field copies onto the match template, marks the header-layout bytes required by those fields, and searches for selector placement that can cover the layout. If the normal match selector budget cannot cover it and jumbo is allowed, it tries jumbo selector capacity.

When allocating a concrete definer, field copies are rebound from header-layout offsets to tag offsets based on chosen selectors, a tag mask is generated, and the cache is searched for an identical selector/mask object. A cache hit increments refcount and reuses the firmware object; a miss creates a firmware definer and inserts it into the cache.

Tag creation for a rule iterates the compressed field-copy list and calls each field's setter. Specialized setters derive fields such as VLAN qualifier, L3 type, ICMP words, source GVMI, and flex parser data rather than copying bits directly.

## Dependencies
The file depends on firmware layout macros, HWS definer declarations, command definer create/destroy, context caps, vport GVMI lookup, peer context xarray, match template storage, and many hardware capability bits for flex parsers, GTPU, VXLAN-GPE, ICMP, MPLS, Geneve, and jumbo DW selectors.

## Integration Points
Matcher creation calls match-template definer init. BWC complex detection and mask splitting call `mlx5hws_definer_calc_layout()` to decide whether a mask fits in one definer. Complex subrule deduplication uses `mlx5hws_definer_create_tag()` to hash subrule match tags. Debug dumping prints selector arrays and masks from created definers.

## Risks
- The conversion tables encode many hardware-specific field mappings; a wrong source/destination offset silently produces incorrect match tags.
- IP address matching requires IP version or ethertype; the code rejects address-only masks.
- Several tunnel, MPLS, ICMP, and flex-parser fields are mutually exclusive or capability-gated; unsupported combinations must fail early.
- Source GVMI tag creation depends on `ctx->ctrl_lock` when peer VHCA lookup is needed.
- Selector fitting is recursive; although bounded by the fixed definer layout, changes to selector limits could affect performance.
- Cache uninit only frees the cache container; all cached objects must be released before context teardown.

## Test/Build Signals
Signals include match template creation for empty, L2, IPv4, IPv6, TCP/UDP, VLAN, tunnel, metadata register, ICMP, GTPU, Geneve, and MPLS masks; expected `-EINVAL`, `-EOPNOTSUPP`, or `-E2BIG` for invalid masks; jumbo fallback where supported; cache reuse/refcounting; tag generation matching expected bytes; BWC complex split triggering on `-E2BIG`; and debug dumps showing selector and mask data.
