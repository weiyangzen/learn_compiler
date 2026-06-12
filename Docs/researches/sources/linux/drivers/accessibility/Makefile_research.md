# Research: sources/linux/drivers/accessibility/Makefile

## Purpose
This Makefile is the build-system entry point for the accessibility driver subtree. It decides which child directories participate in the kernel build based on Kconfig results.

## Important APIs/Data Structures
- `obj-y += braille/`: always descends into the braille subdirectory when `drivers/accessibility` is built.
- `obj-$(CONFIG_SPEAKUP) += speakup/`: conditionally descends into the Speakup subtree only when the core Speakup symbol is enabled.
- The file uses standard kbuild object-list variables rather than custom rules.

## Control Flow
- Kbuild evaluates the object lists during recursive make processing.
- The braille subtree is always visited, but its local Makefile still decides whether any object is emitted.
- The Speakup subtree is skipped entirely unless `CONFIG_SPEAKUP` resolves to `y` or `m`.

## Dependencies
- Depends on symbols declared in [sources/linux/drivers/accessibility/Kconfig](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/accessibility/Kconfig:1) and [sources/linux/drivers/accessibility/speakup/Kconfig](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/accessibility/speakup/Kconfig:1).
- Delegates actual object selection to child Makefiles in `braille/` and `speakup/`.
- Relies on standard kernel kbuild semantics for `obj-y` and `obj-$(CONFIG_...)`.

## Integration Points
- Bridges configuration symbols to compiled output for the two accessibility feature families in this subset.
- Ensures Speakup-generated host tools and composite objects are not considered unless the core feature is enabled.
- Keeps braille support structurally present in the tree even when no braille object is selected locally.

## Risks
- The unconditional `braille/` descent can make the subtree appear active even when `CONFIG_A11Y_BRAILLE_CONSOLE` is off; the real selection happens one layer deeper.
- Any rename or movement of the subordinate directories would break the build immediately because this file hardcodes the paths.
- There is no explanatory comment here, so maintainers must know kbuild conventions to understand why one subtree is unconditional and the other is conditional.

## Test/Build Signals
- This file itself is the primary build signal: it controls whether `braille/Makefile` and `speakup/Makefile` are entered.
- A `CONFIG_SPEAKUP=m` build should produce the Speakup module path, while `CONFIG_SPEAKUP=n` should skip the subtree entirely.
- Braille behavior can be validated by checking whether `braille_console.o` appears only when the subordinate config symbol is enabled.
