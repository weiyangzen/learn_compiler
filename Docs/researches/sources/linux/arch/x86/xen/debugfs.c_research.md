# Research: sources/linux/arch/x86/xen/debugfs.c

## Purpose
Creates the shared Xen debugfs root directory used by other Xen x86 components to publish diagnostics.

## Important APIs/Data Structures
- Static `struct dentry *d_xen_debug` cache.
- `xen_init_debugfs()`: lazily creates and returns `debugfs/xen`.

## Control Flow
The first caller to `xen_init_debugfs()` creates the root directory; later callers reuse the cached dentry. The file itself exposes no additional debug entries.

## Dependencies
- Linux `debugfs` and init infrastructure.
- Consumers in the Xen subtree, for example `p2m.c`, which nests its own directories/files below this root.

## Integration Points
- Built only with `CONFIG_XEN_DEBUG_FS`.
- Acts as shared setup code for any x86 Xen component that wants debugfs output.

## Risks
- Minimal local risk; most behavior depends on downstream users handling a valid dentry correctly.

## Test/Build Signals
- Presence of this file in the build is gated by `CONFIG_XEN_DEBUG_FS`.
- Runtime validation is simple: debugfs should expose a top-level `xen` directory when enabled.
