# Changelog

All notable changes to this project will be documented in this file.

## [v1.4.0](https://github.com/voxpupuli/container-semantic-release/tree/v1.4.0) (2026-12-01)

[Full Changelog](https://github.com/voxpupuli/container-semantic-release/compare/v1.3.0...v1.4.0)

**Implemented enhancements:**

- feat: document/test support for running semantic-release as non-root [\#138](https://github.com/voxpupuli/container-semantic-release/pull/138) ([rwaffen](https://github.com/rwaffen))
- feat: add socat for proxy connections in air gapped environments [\#135](https://github.com/voxpupuli/container-semantic-release/pull/135) ([rwaffen](https://github.com/rwaffen))
- feat: add semantic-release-composer plugin [\#128](https://github.com/voxpupuli/container-semantic-release/pull/128) ([rwaffen](https://github.com/rwaffen))
- feat: use modern git cli options [\#127](https://github.com/voxpupuli/container-semantic-release/pull/127) ([rwaffen](https://github.com/rwaffen))
- feat: use latest node and latest alpine versions [\#101](https://github.com/voxpupuli/container-semantic-release/pull/101) ([rwaffen](https://github.com/rwaffen))
- feat: update to alpine 3.22 \(node 24.10\) [\#89](https://github.com/voxpupuli/container-semantic-release/pull/89) ([rwaffen](https://github.com/rwaffen))
- feat: use vendor free naming [\#88](https://github.com/voxpupuli/container-semantic-release/pull/88) ([rwaffen](https://github.com/rwaffen))
- feat: change standard-version to commit-and-tag-version [\#85](https://github.com/voxpupuli/container-semantic-release/pull/85) ([rwaffen](https://github.com/rwaffen))

**Fixed bugs:**

- `generateNotes` crashes with `TypeError: headerPartial is not a function` \(incompatible bundled deps\) [\#146](https://github.com/voxpupuli/container-semantic-release/issues/146)
- fix: use conventional-changelog-angular 9 instead 8 to fix dependencies [\#147](https://github.com/voxpupuli/container-semantic-release/pull/147) ([rwaffen](https://github.com/rwaffen))
- fix: update git safe.directory configuration and remove redundant script [\#137](https://github.com/voxpupuli/container-semantic-release/pull/137) ([rwaffen](https://github.com/rwaffen))
- fix: restore semantic release notes generation [\#136](https://github.com/voxpupuli/container-semantic-release/pull/136) ([rwaffen](https://github.com/rwaffen))
- fix: update entrypoint script references from docker to container [\#102](https://github.com/voxpupuli/container-semantic-release/pull/102) ([rwaffen](https://github.com/rwaffen))

**Merged pull requests:**

- fix\(deps\): update dependency semantic-release to v26.0.1 [\#153](https://github.com/voxpupuli/container-semantic-release/pull/153) ([renovate[bot]](https://github.com/apps/renovate))
- fix\(deps\): update dependency semantic-release to v26 [\#152](https://github.com/voxpupuli/container-semantic-release/pull/152) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update node.js to v26 [\#151](https://github.com/voxpupuli/container-semantic-release/pull/151) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update dependency conventional-changelog-writer to v9.3.0 [\#150](https://github.com/voxpupuli/container-semantic-release/pull/150) ([renovate[bot]](https://github.com/apps/renovate))
- fix\(deps\): update dependency conventional-changelog-conventionalcommits to v10.4.1 [\#149](https://github.com/voxpupuli/container-semantic-release/pull/149) ([renovate[bot]](https://github.com/apps/renovate))
- fix\(deps\): update dependency conventional-changelog-conventionalcommits to v10.4.0 [\#144](https://github.com/voxpupuli/container-semantic-release/pull/144) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update dependency conventional-changelog-writer to v9.2.1 [\#143](https://github.com/voxpupuli/container-semantic-release/pull/143) ([renovate[bot]](https://github.com/apps/renovate))
- fix\(deps\): update dependency semantic-release to v25.0.9 [\#142](https://github.com/voxpupuli/container-semantic-release/pull/142) ([renovate[bot]](https://github.com/apps/renovate))
- fix: update npm and fix cves [\#134](https://github.com/voxpupuli/container-semantic-release/pull/134) ([rwaffen](https://github.com/rwaffen))
- fix\(deps\): update semantic-release monorepo \(major\) [\#131](https://github.com/voxpupuli/container-semantic-release/pull/131) ([renovate[bot]](https://github.com/apps/renovate))
- fix\(deps\): update dependency commit-and-tag-version to v13 [\#129](https://github.com/voxpupuli/container-semantic-release/pull/129) ([renovate[bot]](https://github.com/apps/renovate))
- fix\(deps\): update dependency conventional-changelog-conventionalcommits to v10 [\#124](https://github.com/voxpupuli/container-semantic-release/pull/124) ([renovate[bot]](https://github.com/apps/renovate))
- fix\(deps\): update dependency conventional-changelog to v8 [\#123](https://github.com/voxpupuli/container-semantic-release/pull/123) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update actions/checkout action to v7 [\#117](https://github.com/voxpupuli/container-semantic-release/pull/117) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update dependabot/fetch-metadata action to v3 [\#114](https://github.com/voxpupuli/container-semantic-release/pull/114) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update davidanson/markdownlint-cli2-action action to v23 [\#113](https://github.com/voxpupuli/container-semantic-release/pull/113) ([renovate[bot]](https://github.com/apps/renovate))
- build\(deps-dev\): Update github\_changelog\_generator requirement from ~\> 1.17.0 to ~\> 1.18.0 [\#112](https://github.com/voxpupuli/container-semantic-release/pull/112) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps-dev\): Update github\_changelog\_generator requirement from ~\> 1.16.4 to ~\> 1.17.0 [\#110](https://github.com/voxpupuli/container-semantic-release/pull/110) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): update docker/build-push-action action to v7 [\#108](https://github.com/voxpupuli/container-semantic-release/pull/108) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update actions/upload-artifact action to v7 [\#106](https://github.com/voxpupuli/container-semantic-release/pull/106) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update dependabot/fetch-metadata action to v2.5.0 [\#105](https://github.com/voxpupuli/container-semantic-release/pull/105) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update davidanson/markdownlint-cli2-action action to v22 [\#98](https://github.com/voxpupuli/container-semantic-release/pull/98) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update actions/checkout action to v6 [\#97](https://github.com/voxpupuli/container-semantic-release/pull/97) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(docs\): correct typos and formatting in README.md [\#96](https://github.com/voxpupuli/container-semantic-release/pull/96) ([rwaffen](https://github.com/rwaffen))
- chore\(deps\): update davidanson/markdownlint-cli2-action action to v21 [\#95](https://github.com/voxpupuli/container-semantic-release/pull/95) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update node.js to v24.11.1 [\#94](https://github.com/voxpupuli/container-semantic-release/pull/94) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update node.js to v24.11.0 [\#93](https://github.com/voxpupuli/container-semantic-release/pull/93) ([renovate[bot]](https://github.com/apps/renovate))
- chore\(deps\): update actions/upload-artifact action to v5 [\#91](https://github.com/voxpupuli/container-semantic-release/pull/91) ([renovate[bot]](https://github.com/apps/renovate))
- fix\(deps\): update semantic-release monorepo \(major\) [\#90](https://github.com/voxpupuli/container-semantic-release/pull/90) ([renovate[bot]](https://github.com/apps/renovate))

## [v1.3.0](https://github.com/voxpupuli/container-semantic-release/tree/v1.3.0) (2025-10-01)

[Full Changelog](https://github.com/voxpupuli/container-semantic-release/compare/v1.2.0...v1.3.0)

**Implemented enhancements:**

- feat: add standard-version and conventional-changelog as alternativ changelog generators [\#69](https://github.com/voxpupuli/container-semantic-release/pull/69) ([rwaffen](https://github.com/rwaffen))

**Merged pull requests:**

- build\(deps\): Bump library/node from 24.8.0-alpine3.21 to 24.9.0-alpine3.21 [\#79](https://github.com/voxpupuli/container-semantic-release/pull/79) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix\(deps\): update dependency semantic-release-pypi to v5 [\#78](https://github.com/voxpupuli/container-semantic-release/pull/78) ([renovate[bot]](https://github.com/apps/renovate))
- fix\(deps\): update dependency conventional-changelog-conventionalcommits to v9 [\#77](https://github.com/voxpupuli/container-semantic-release/pull/77) ([renovate[bot]](https://github.com/apps/renovate))
- build\(deps\): Bump library/node from 24.7.0-alpine3.21 to 24.8.0-alpine3.21 [\#75](https://github.com/voxpupuli/container-semantic-release/pull/75) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump library/node from 24.6.0-alpine3.21 to 24.7.0-alpine3.21 [\#74](https://github.com/voxpupuli/container-semantic-release/pull/74) ([dependabot[bot]](https://github.com/apps/dependabot))
- docs: Update README with usage examples for semantic-release and standard-version [\#72](https://github.com/voxpupuli/container-semantic-release/pull/72) ([rwaffen](https://github.com/rwaffen))
- build\(deps\): Bump library/node from 24.5.0-alpine3.21 to 24.6.0-alpine3.21 [\#71](https://github.com/voxpupuli/container-semantic-release/pull/71) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump library/node from 24.4.1-alpine3.21 to 24.5.0-alpine3.21 [\#67](https://github.com/voxpupuli/container-semantic-release/pull/67) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump library/node from 24.4.0-alpine3.21 to 24.4.1-alpine3.21 [\#66](https://github.com/voxpupuli/container-semantic-release/pull/66) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump library/node from 24.3.0-alpine3.21 to 24.4.0-alpine3.21 [\#65](https://github.com/voxpupuli/container-semantic-release/pull/65) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump library/node from 24.2.0-alpine3.21 to 24.3.0-alpine3.21 [\#64](https://github.com/voxpupuli/container-semantic-release/pull/64) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump library/node from 24.1.0-alpine3.21 to 24.2.0-alpine3.21 [\#62](https://github.com/voxpupuli/container-semantic-release/pull/62) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump library/node from 24.0.2-alpine3.21 to 24.1.0-alpine3.21 [\#61](https://github.com/voxpupuli/container-semantic-release/pull/61) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump library/node from 24.0.1-alpine3.21 to 24.0.2-alpine3.21 [\#60](https://github.com/voxpupuli/container-semantic-release/pull/60) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump library/node from 24.0.0-alpine3.21 to 24.0.1-alpine3.21 [\#58](https://github.com/voxpupuli/container-semantic-release/pull/58) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump library/node from 23.11.0-alpine3.21 to 24.0.0-alpine3.21 [\#57](https://github.com/voxpupuli/container-semantic-release/pull/57) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump library/node from 23.10.0-alpine3.21 to 23.11.0-alpine3.21 [\#54](https://github.com/voxpupuli/container-semantic-release/pull/54) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v1.2.0](https://github.com/voxpupuli/container-semantic-release/tree/v1.2.0) (2025-03-18)

[Full Changelog](https://github.com/voxpupuli/container-semantic-release/compare/v1.1.0...v1.2.0)

**Implemented enhancements:**

- feat: update alpine [\#50](https://github.com/voxpupuli/container-semantic-release/pull/50) ([rwaffen](https://github.com/rwaffen))
- fix: improve docu and code to run/build SR locally [\#49](https://github.com/voxpupuli/container-semantic-release/pull/49) ([rwaffen](https://github.com/rwaffen))

**Merged pull requests:**

- build\(deps\): Bump node from 23.9.0-alpine3.20 to 23.10.0-alpine3.20 [\#48](https://github.com/voxpupuli/container-semantic-release/pull/48) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump node from 23.4.0-alpine3.20 to 23.9.0-alpine3.20 [\#46](https://github.com/voxpupuli/container-semantic-release/pull/46) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump @semantic-release/exec from 6.0.3 to 7.0.3 [\#43](https://github.com/voxpupuli/container-semantic-release/pull/43) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump node from 23.3.0-alpine3.20 to 23.4.0-alpine3.20 [\#37](https://github.com/voxpupuli/container-semantic-release/pull/37) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump node from 23.2.0-alpine3.20 to 23.3.0-alpine3.20 [\#36](https://github.com/voxpupuli/container-semantic-release/pull/36) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump node from 23.1.0-alpine3.20 to 23.2.0-alpine3.20 [\#35](https://github.com/voxpupuli/container-semantic-release/pull/35) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump node from 23.0.0-alpine3.20 to 23.1.0-alpine3.20 [\#34](https://github.com/voxpupuli/container-semantic-release/pull/34) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v1.1.0](https://github.com/voxpupuli/container-semantic-release/tree/v1.1.0) (2024-10-24)

[Full Changelog](https://github.com/voxpupuli/container-semantic-release/compare/v1.0.0...v1.1.0)

**Implemented enhancements:**

- feat: add mattermost notification [\#31](https://github.com/voxpupuli/container-semantic-release/pull/31) ([rwaffen](https://github.com/rwaffen))
- feat: Add RocketChat notification script and a way to add additional ca certificates [\#24](https://github.com/voxpupuli/container-semantic-release/pull/24) ([rwaffen](https://github.com/rwaffen))
- fix: prevent ENOGITREPO [\#19](https://github.com/voxpupuli/container-semantic-release/pull/19) ([rwaffen](https://github.com/rwaffen))

**Merged pull requests:**

- build\(deps\): Bump semantic-release-pypi from 3.0.2 to 4.0.1 [\#30](https://github.com/voxpupuli/container-semantic-release/pull/30) ([dependabot[bot]](https://github.com/apps/dependabot))
- doc: use tagFormat default of v1.2.3, remove not needed slack plugin, fix spelling [\#29](https://github.com/voxpupuli/container-semantic-release/pull/29) ([rwaffen](https://github.com/rwaffen))
- build\(deps\): Bump node from 22.9.0-alpine3.20 to 23.0.0-alpine3.20 [\#26](https://github.com/voxpupuli/container-semantic-release/pull/26) ([dependabot[bot]](https://github.com/apps/dependabot))
- doc: add how to update a metadata.json, also update general example config [\#22](https://github.com/voxpupuli/container-semantic-release/pull/22) ([rwaffen](https://github.com/rwaffen))
- build\(deps\): Bump @semantic-release/github from 10.3.5 to 11.0.0 [\#21](https://github.com/voxpupuli/container-semantic-release/pull/21) ([dependabot[bot]](https://github.com/apps/dependabot))
- doc: add info on how to run locally with git+ssh remotes [\#20](https://github.com/voxpupuli/container-semantic-release/pull/20) ([rwaffen](https://github.com/rwaffen))
- build\(deps\): Bump node from 22.8.0-alpine3.20 to 22.9.0-alpine3.20 [\#18](https://github.com/voxpupuli/container-semantic-release/pull/18) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v1.0.0](https://github.com/voxpupuli/container-semantic-release/tree/v1.0.0) (2024-09-24)

[Full Changelog](https://github.com/voxpupuli/container-semantic-release/compare/73e08a4630f0436542ca43350e61bbd698cba22d...v1.0.0)

**Implemented enhancements:**

- fix: add conventional-changelog-conventionalcommits plugin and sort list [\#16](https://github.com/voxpupuli/container-semantic-release/pull/16) ([rwaffen](https://github.com/rwaffen))
- feat: do multi stage build, remove package-lock.json, add usage for gitlab to README [\#14](https://github.com/voxpupuli/container-semantic-release/pull/14) ([rwaffen](https://github.com/rwaffen))
- fix: remove github-milestones plugin because of CVEs and usage [\#10](https://github.com/voxpupuli/container-semantic-release/pull/10) ([rwaffen](https://github.com/rwaffen))
- feat: add container build [\#2](https://github.com/voxpupuli/container-semantic-release/pull/2) ([rwaffen](https://github.com/rwaffen))

**Merged pull requests:**

- doc: Extend docu with helpful links and examples for .releaserc.yaml [\#15](https://github.com/voxpupuli/container-semantic-release/pull/15) ([rwaffen](https://github.com/rwaffen))
- build\(deps\): Bump @semantic-release/github from 10.3.4 to 10.3.5 [\#13](https://github.com/voxpupuli/container-semantic-release/pull/13) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump node from 22.8.0-alpine3.20 to 22.9.0-alpine3.20 [\#12](https://github.com/voxpupuli/container-semantic-release/pull/12) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump @semantic-release/github from 10.3.3 to 10.3.4 [\#9](https://github.com/voxpupuli/container-semantic-release/pull/9) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump semantic-release from 24.1.0 to 24.1.1 [\#8](https://github.com/voxpupuli/container-semantic-release/pull/8) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): Bump @semantic-release/github from 10.3.2 to 10.3.3 [\#5](https://github.com/voxpupuli/container-semantic-release/pull/5) ([dependabot[bot]](https://github.com/apps/dependabot))



\* *This Changelog was automatically generated by [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator)*
