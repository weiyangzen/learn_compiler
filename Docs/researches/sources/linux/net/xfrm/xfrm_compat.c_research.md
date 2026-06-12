# Research: sources/linux/net/xfrm/xfrm_compat.c

## Purpose
`xfrm_compat.c` translates XFRM netlink messages between native 64-bit kernel layout and 32-bit compat userspace layout. It handles structure padding differences, attribute copying, and socket policy option conversion.

## Important APIs/data structures
- Compat message structures mirror XFRM uapi structures with 32-bit alignment: `compat_xfrm_userpolicy_info`, `compat_xfrm_usersa_info`, `compat_xfrm_user_acquire`, `compat_xfrm_userspi_info`, and expire variants.
- `compat_msg_min[]` and `compat_policy[]` define minimum payload and attribute validation sizes.
- Translation helpers include `xfrm_xlate64()`, `xfrm_alloc_compat()`, `xfrm_user_rcv_msg_compat()`, and `xfrm_user_policy_compat()`.
- `struct xfrm_translator xfrm_translator` registers the compat hooks.

## Control flow
Kernel-to-userspace translation allocates or reuses a frag-list skb, creates a compat netlink header with `xfrm_nlmsg_put_compat()`, then copies or shrinks native payloads and attributes. Userspace-to-kernel translation parses compat attributes, calculates the native length, allocates a native message when needed, expands padded structures, and copies attributes with adjusted sizes. Module init registers the translator; exit unregisters it.

## Dependencies
The file depends on netlink parsing/copy helpers, XFRM uapi and kernel message size tables, `xfrma_policy[]` from the main user API, compat support, and `WANT_COMPAT_NETLINK_MESSAGES` selected by Kconfig.

## Integration points
It plugs into XFRM user netlink through `xfrm_register_translator()`. It also handles `xfrm_user_policy` socket option data by inserting native padding before templates. New XFRM attributes, including IP-TFS attributes, must be added here to remain visible to compat applications.

## Risks
Padding and length mismatches are the primary risk. A new message or attribute omitted from both translation directions can return `-EOPNOTSUPP` or silently mis-size messages. The code assumes compat messages are not larger than native equivalents and warns if that invariant fails.

## Test/build signals
Build with `CONFIG_XFRM_USER_COMPAT`. Runtime signals include 32-bit tools successfully adding, dumping, and receiving XFRM states/policies, correct translation of expire/acquire/allocspi messages, and compat handling for IP-TFS attributes through `XFRMA_IPTFS_PKT_SIZE`.
