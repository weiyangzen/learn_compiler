# Research: sources/linux/scripts/Makefile.dtbinst

## Purpose
`Makefile.dtbinst` installs built device tree blobs into `INSTALL_DTBS_PATH`.

## Important APIs/data structures
It reads `$(obj)/dtbs-list`, computes `dtbs`, defines destination `dst`, and uses `cmd_dtb_install` with `install -D -m 0644`.

## Control flow
The makefile converts entries in `dtbs-list` into destination targets. For `CONFIG_ARCH_WANT_FLAT_DTB_INSTALL`, it creates additional rules that flatten directory components. The default target depends on all destination files.

## Dependencies
It depends on `include/config/auto.conf`, `Kbuild.include`, prebuilt DTBs, and the generated `dtbs-list`.

## Integration points
Top-level `dtbs_install` flows use it to populate installed kernel DTB directories.

## Risks
Incorrect `dtbs-list` contents install the wrong files or omit DTBs. Flattened installation may collide if different directories contain same-named DTBs.

## Test/build signals
Expected signal is installed `.dtb`/`.dtbo` files under `INSTALL_DTBS_PATH` with mode `0644`.
