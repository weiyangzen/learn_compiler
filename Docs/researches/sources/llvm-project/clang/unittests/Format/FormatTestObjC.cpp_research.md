# Research: sources/llvm-project/clang/unittests/Format/FormatTestObjC.cpp

Source group: `group-006120-8904c27df671`
Grouped report: `Docs/researches/groups/group-006120-8904c27df671_research.md`

## `sources/llvm-project/clang/unittests/Format/FormatTestObjC.cpp`
- Purpose: comprehensive Objective-C / Objective-C++ formatter suite covering language detection, `@interface/@implementation/@protocol`, method declarations and message sends, literals, blocks, attributes, generics, and ObjC-specific control constructs.
- Important symbols/configuration: `FormatTestObjC` inherits `FormatTestBase`, sets `Style.Language = FormatStyle::LK_ObjC` in the constructor, and overrides `getDefaultStyle()`. The file also defines local `verifyFormat`/`verifyIncompleteFormat` macros forwarding file/line metadata. Tests mutate `BreakBeforeBraces`, `BraceWrapping`, `ObjCBinPackProtocolList`, `PackParameters.BinPack`, `ContinuationIndentWidth`, `ObjCBreakBeforeNestedBlockParam`, `SpacesInContainerLiterals`, `AttributeMacros`, and style presets (`LLVM`, `Google`, `Chromium`, `Mozilla`, `WebKit`).
- Dependencies: `FormatTestBase.h`, `getStyle(...)` for language auto-detection, and `FormatStyle` presets. This file depends heavily on mixed-language disambiguation between ObjC, C++, and ObjC++ token streams.
- Integration role: serves both as detection contract and formatting contract. Early tests verify language classification in headers/stdin using ObjC syntax markers (`@interface`, `NS_ENUM`, `NSString`, `@"..."`, array/dict literals). Later tests validate method selector alignment, nested message expressions, block parameters, property/attribute handling, and Objective-C literals (`@[]`, `@{}`, `@(...)`, `@selector`, `@protocol`).
- Risks: this is one of the highest-ambiguity suites because ObjC syntax overlaps with C++ (`[]`, `class`, attributes, lambdas/structured bindings in ObjC++). Several tests exist purely to prevent misclassification, and there are explicit `FIXME`s around indentation and lambda confusion. Small tokenizer changes can shift many alignment expectations.
- Study notes: the most instructive areas are `DetectsObjCInHeaders`, `FormatObjCMethodDeclarations`, `FormatObjCMethodExpr`, `ObjCDictLiterals`, `ObjCArrayLiterals`, `DisambiguatesCallsFromCppLambdas`, `BreakLineBeforeNestedBlockParam`, and the attribute macro tests.
