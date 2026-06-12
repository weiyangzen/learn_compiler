# Research: sources/linux/include/linux/netfilter/ipset/ip_set_list.h

## Purpose
`ip_set_list.h` defines default and boundary sizes for list-based ipsets and imports list ipset UAPI definitions.

## Important APIs/Data Structures
- `IP_SET_LIST_DEFAULT_SIZE` is 8.
- `IP_SET_LIST_MIN_SIZE` is 4.
- `IP_SET_LIST_MAX_SIZE` is 65536.
- The included UAPI header supplies netlink attributes and user-visible list-set constants.

## Control Flow
The file has no functions. List-set creation code uses the constants to default and validate the number of member set references a list can hold.

## Dependencies
The only explicit dependency is `uapi/linux/netfilter/ipset/ip_set_list.h`. Consumers also depend on generic ipset reference management from `ip_set.h`.

## Integration Points
List ipset implementations use these constants while creating sets that contain other sets. The bounds influence nested set reference handling, dump/list behavior, and add/delete validation.

## Risks
The maximum list size can imply many referenced sets, so validation must pair the size limit with reference accounting. Changing defaults or limits can alter memory use and user-visible behavior. Small minimum sizes must match assumptions in list storage allocation.

## Test/Build Signals
Build list ipset support and run create tests at default, minimum, maximum, and over-maximum sizes. Add/delete/list tests should verify reference counts and nested set behavior.
