# CHANGELOG

## [v1.16.0](https://github.com/zenstruck/browser/releases/tag/v1.16.0)

December 12th, 2026 - [v1.15.0...v1.16.0](https://github.com/zenstruck/browser/compare/v1.15.0...v1.16.0)

* b61ce52 feat: add HTML and API browsers (#233) by @kbond

## [v1.15.0](https://github.com/zenstruck/browser/releases/tag/v1.15.0)

November 26th, 2026 - [v1.14.0...v1.15.0](https://github.com/zenstruck/browser/compare/v1.14.0...v1.15.0)

* 63e7675 feat: support JSONPath expressions in `Json` (#231) by @norkunas
* 6294741 docs: note that default http options does not apply to `visit()` (#230) by @Amoifr
* cb70ce1 fix(playwright): include uncaught JavaScript errors in console logs (#229) by @kbond
* 4a028af docs: add agent instructions by @kbond

## [v1.14.0](https://github.com/zenstruck/browser/releases/tag/v1.14.0)

November 6th, 2026 - [v1.13.0...v1.14.0](https://github.com/zenstruck/browser/compare/v1.13.0...v1.14.0)

* 3aa1eaf ci: test PHP 8.6 (#217) by @kbond
* 9084e29 fix: detect Symfony 8.2 exception pages (#217) by @kbond
* dddbd85 ci: test Symfony 8.2 (#217) by @kbond
* f7a1920 refactor(playwright): let the registry manage sessions (#217) by @kbond
* 84128ad refactor(playwright): inherit page timeout defaults (#217) by @kbond
* c3cb836 fix(playwright): use native action timeout options (#217) by @kbond
* 271065a chore(playwright): require Symfony bridge 0.12 (#217) by @kbond
* 65df2f5 ci: unpin Playwright (#217) by @kbond
* 9a0213b feat(playwright): use native waits for actions and assertions (#227) by @kbond
* ee9516b test: run the Playwright suite with and without Turbo (#227) by @kbond
* 5ce3520 docs: move `README` security policy to the end [skip ci] by @kbond

## [v1.13.0](https://github.com/zenstruck/browser/releases/tag/v1.13.0)

October 10th, 2026 - [v1.12.0...v1.13.0](https://github.com/zenstruck/browser/compare/v1.12.0...v1.13.0)

* b44a1a5 feat: allow injecting the http session into `use()` (#213) by @Amoifr, @kbond
* 571a7c4 ci: pin Playwright to 1.62.1 (#216) by @kbond
* 7de7e8a test: unique artifact filenames to fix a race under paratest (#209) by @Amoifr
* d0f90bf fix: fail when acting on the browser after an expected exception (#207) by @Amoifr, @kbond
* ba0876d fix: don't mutate the default http options when merging request options (#210) by @Amoifr, @kbond

## [v1.12.0](https://github.com/zenstruck/browser/releases/tag/v1.12.0)

August 24th, 2026 - [v1.11.0...v1.12.0](https://github.com/zenstruck/browser/compare/v1.11.0...v1.12.0)

* 3716980 feat(playwright): use the playwright bundle configuration when registered (#206) by @kbond
* 610be4f test: support phpunit 11, 12 and 13, and run the suite with paratest (#205) by @kbond
* f7df9e3 chore: drop EOL Symfony 8.0 from the ci matrix (#205) by @kbond
* f59df24 test: enable and cover the browser extension (#205) by @kbond
* 00cb74a chore: remove stray `attachment.zip` from the project root (#205) by @kbond
* e0d7b34 test: run the suite with paratest (#205) by @kbond
* 2bccfee test: support phpunit 11, 12 and 13 (#205) by @kbond
* 284ac22 fix: Mink deprecation (#203) by @kbond

## [v1.11.0](https://github.com/zenstruck/browser/releases/tag/v1.11.0)

August 23rd, 2026 - [v1.10.1...v1.11.0](https://github.com/zenstruck/browser/compare/v1.10.1...v1.11.0)

* bc55af1 docs: document the shared redirect and profiling api (#198) by @kbond
* 8cd15fe fix: honor `BROWSER_FOLLOW_REDIRECTS` in the `PlaywrightBrowser` (#198) by @kbond
* 8be888f feat: Add `PlaywrightBrowser` (#195) by @kbond
* fc18b96 fix: phpstan doc comment (#178) by @flohw
* a3d56cc feat: make saved artifact paths clickable (#165) by @aaa2000, LDA
* 9394362 fix: detect Symfony 7.4+ exception pages (#197) by @kbond
* 88dfebd doc: Standardize `README` security policy section (#193) by @Copilot
* 7566f2e chore!: bump minimum PHP version to 8.2 (#196) by @kbond

## [v1.10.1](https://github.com/zenstruck/browser/releases/tag/v1.10.1)

May 28th, 2026 - [v1.10.0...v1.10.1](https://github.com/zenstruck/browser/compare/v1.10.0...v1.10.1)

* 1674f9c fix: mink deprecation (#192) by @kbond

## [v1.10.0](https://github.com/zenstruck/browser/releases/tag/v1.10.0)

January 8th, 2026 - [v1.9.1...v1.10.0](https://github.com/zenstruck/browser/compare/v1.9.1...v1.10.0)

* 9d7dbe9 chore: support Symfony 8 (#184) by @nikophil, @kbond
* 1831b54 fix: Remove deprecated `ReflectionProperty::setAccessible()` (#187) by @deluxetom
* 5105bdb fix: resolve false positive on jsonMatches (#179) by @flohw
* 8a59547 doc: fix PHP syntax in `README.md` on use functions (#170) by @welcoMattic

## [v1.9.1](https://github.com/zenstruck/browser/releases/tag/v1.9.1)

November 5th, 2024 - [v1.9.0...v1.9.1](https://github.com/zenstruck/browser/compare/v1.9.0...v1.9.1)

* 53bbc83 minor: unpack Foundry 2 proxies (#160) by @kbond

## [v1.9.0](https://github.com/zenstruck/browser/releases/tag/v1.9.0)

October 20th, 2024 - [v1.8.1...v1.9.0](https://github.com/zenstruck/browser/compare/v1.8.1...v1.9.0)

* 6175462 feat: add `BROWSER_ALWAYS_START_WEBSERVER` env var (#156) by @kbond
* d3a52e9 feat: deprecate foundry integration (#154) by @kbond
* 3b4d4a4 minor: fix tests (#154) by @kbond
* d90bad9 minor: sca (#154) by @kbond

## [v1.8.1](https://github.com/zenstruck/browser/releases/tag/v1.8.1)

February 21st, 2024 - [v1.8.0...v1.8.1](https://github.com/zenstruck/browser/compare/v1.8.0...v1.8.1)

* d933d4e minor: set KernelBrowser:: protected (#146) by @nikophil
* c1add1b fix: deprecation warning from PHPUnit (#145) by @Chris53897, @Chris8934
* 66188ad chore: update ci (#144) by @kbond

## [v1.8.0](https://github.com/zenstruck/browser/releases/tag/v1.8.0)

February 7th, 2024 - [v1.7.0...v1.8.0](https://github.com/zenstruck/browser/compare/v1.7.0...v1.8.0)

* f7ac67a feat: Allow `selectFieldOptions` to deselect all values (#143) by @kbond, @notFloran
* 4ad6074 doc: Fix typo in readme (#140) by @t-richard
* fbdc2cd minor: add "dev" to `composer.json` tags by @kbond
* 7144c6a fix: Complex test name normalization (#139) by @flohw

## [v1.7.0](https://github.com/zenstruck/browser/releases/tag/v1.7.0)

December 14th, 2023 - [v1.6.0...v1.7.0](https://github.com/zenstruck/browser/compare/v1.6.0...v1.7.0)

* 89c1112 feat: phpunit 10 support (#137) by @raneomik, marek
* 7de7c02 fix: asserting `json->decoded()` on zeros (#136) by @norkunas

## [v1.6.0](https://github.com/zenstruck/browser/releases/tag/v1.6.0)

October 31st, 2023 - [v1.5.0...v1.6.0](https://github.com/zenstruck/browser/compare/v1.5.0...v1.6.0)

* 41af33b feat: support Symfony 7.0 (#134) by @kbond

## [v1.5.0](https://github.com/zenstruck/browser/releases/tag/v1.5.0)

October 23rd, 2023 - [v1.4.0...v1.5.0](https://github.com/zenstruck/browser/compare/v1.4.0...v1.5.0)

* ec27abb fix: preserving dots in query string (#132) by @norkunas
* 7b8a982 minor: allow Symfony 7.0 (#130) by @kbond
* 9b4887d minor(ci): remove php version from fixcs job by @kbond
* 2e738a6 feat: Allow to use `Psr\Container\ContainerInterface` in `->use` callback (#129) by @norkunas
* 48bb602 feat: Enable overriding of HTTP methods (#126) by @nathan-de-pachtere
* 45cc396 fix(tests): deprecations (#123) by @kbond

## [v1.4.0](https://github.com/zenstruck/browser/releases/tag/v1.4.0)

February 21st, 2023 - [v1.3.0...v1.4.0](https://github.com/zenstruck/browser/compare/v1.3.0...v1.4.0)

* a99150a doc: document `BROWSER_SOURCE_DEBUG` by @kbond
* d64b773 feat: add `KernelBrowser::assertContentType()` and prevent saving corrupt files (#121) by @welcoMattic

## [v1.3.0](https://github.com/zenstruck/browser/releases/tag/v1.3.0)

February 15th, 2023 - [v1.2.0...v1.3.0](https://github.com/zenstruck/browser/compare/v1.2.0...v1.3.0)

* 25c5ea5 fix(tests): deprecation (#119) by @kbond
* ab4b548 fix(ci): don't run fixcs/sync-with-template on forks (#119) by @kbond
* d03de6a fix: enable attaching `\SplFileInfo` objects (#119) by @kbond
* 90e99fc feat: require php 8+ (#117) by @kbond
* f4596c8 fix: Json::assertMissing/assertHas better handle empty-ish values (#116) by @flohw
* 0173c11 fix(ci): add token by @kbond
* ea600b7 chore(ci): fix by @kbond
* 3fe911f chore: update ci config (#114) by @kbond
* 9f6024a fix: tests (#113) by @kbond
* 301e072 [minor] adjust sca (#111) by @kbond
* b5f7b4a [minor] adjust `Browser::content()` and add test (#111) by @kbond
* 29fbc93 [minor] cs fixes (#111) by @kbond
* 51bb8b1 [feature] Add `Browser::content()` to fetch the raw response body (#109) by @benr77

## [v1.2.0](https://github.com/zenstruck/browser/releases/tag/v1.2.0)

August 29th, 2022 - [v1.1.0...v1.2.0](https://github.com/zenstruck/browser/compare/v1.1.0...v1.2.0)

* 0b61a6a [doc] document `assertMatchesSchema()` (#106) by @nikophil
* 29171b7 [feature] add `Json::assertMatchesSchema()` (#102) by @nikophil
* 1466827 [feature] add doubleClick and rightClick to PantherBrowser (#104) by @Chris53897, @kbond, Christopher Georg <christopher.georg@sr-travel.de>
* fc51e88 [minor] update phpstan baseline (#105) by @Chris53897, Christopher Georg <christopher.georg@sr-travel.de>
* adf645f [minor] migrate phpunit config-file to version 9 (#103) by @Chris53897, Christopher Georg <christopher.georg@sr-travel.de>
* ea84ec6 [feature] Assert that an header is not present (#98) by @nitneuk
* 157ce84 [minor] locally cache decoded json (#95) by @kbond
* c860ff9 [doc] add note/link to full `zenstruck/assert` expectation API (#95) by @kbond
* 0f88a45 [minor] cs fixes (#95) by @kbond
* cd3cce3 [doc] Fix typo in example AppBrowser use statement (#94) by @jwage
* 3858d04 [minor] small adjustments by @kbond
* 90393a9 [feature] add `Json::assertHas()`/`assertMissing()`/`assertThat()`/`assertThatEach()` (#92) by @nikophil
* 7efe89e [doc] document accessing `Crawler` instance by @kbond
* 53257c7 [minor] add Symfony 6.1 to build matrix (#90) by @kbond
* 954b858 [minor] document and help with some auth edge cases (#89) by @kbond
* 00aea30 [minor] disable profile collection by default in tests (#89) by @kbond
* 6f4a162 [minor] refactor tests (#89) by @kbond

## [v1.1.0](https://github.com/zenstruck/browser/releases/tag/v1.1.0)

April 14th, 2022 - [v1.0.0...v1.1.0](https://github.com/zenstruck/browser/compare/v1.0.0...v1.1.0)

* 582d70f [feature] add authentication assertions to `KernelBrowser` (#84) by @kbond
* d30d5d6 [doc] Readme: remove $ to allow github copy/paste of the command (#87) by @staabm
* acc0129 [minor] Browser::saveCurrentState() as "real" html (#86) by @kbond
* 6f420ae [bug] fix debugging source when exception is detected (#88) by @kbond

## [v1.0.0](https://github.com/zenstruck/browser/releases/tag/v1.0.0)

April 8th, 2022 - _[Initial Release](https://github.com/zenstruck/browser/commits/v1.0.0)_
