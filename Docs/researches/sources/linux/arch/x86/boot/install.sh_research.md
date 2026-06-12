# Research: sources/linux/arch/x86/boot/install.sh

## Purpose
Legacy `make install` helper for x86 kernels. It copies the newly built kernel and System.map into an install directory, rotates old copies, and tries to refresh a LILO-based bootloader configuration.

## Important APIs/Data Structures
- The script expects four positional arguments: kernel version, kernel image path, System.map path, and install directory.
- It renames existing `vmlinuz` and `System.map` files to `.old` variants before copying new ones into place.
- Post-copy bootloader refresh prefers `/sbin/lilo`, then `/etc/lilo/install`, else falls back to `sync` and a warning.

## Control Flow
The script exits on the first failure, rotates old kernel artifacts if they exist, copies the new image and map into the target directory, then probes for a LILO installer path. If neither LILO entry point exists it does not fail the copy; it only syncs and warns that LILO could not be found.

## Dependencies
Relies on standard shell utilities like `mv`, `cat`, `cp`, and `sync`, plus an optional LILO installation utility on the host.

## Integration Points
Intended as the backend for `make install` in traditional BIOS/LILO environments. It is purely a host-side deployment helper, not part of runtime boot logic.

## Risks
The script assumes a very old-school installation model and does not understand modern bootloaders, packaging systems, or atomic installs. It also uses unquoted positional paths, so spaces or odd shell characters in the destination path would be problematic.

## Test/Build Signals
Build/test signal is that the target directory ends up with refreshed `vmlinuz` and `System.map` files. Operational success on a real system depends on whether LILO exists and updates the boot sector correctly.
